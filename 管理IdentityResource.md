## 创建IdentityResource

```
public async Task<IActionResult> Create(IdentityResourcesCreateViewModel identityResourcesCreateViewModel)
        {
            if (ModelState.IsValid)
            {
                IdentityResource identityResource = await CreateIdentityResource(identityResourcesCreateViewModel.Name, identityResourcesCreateViewModel.DisplayName, identityResourcesCreateViewModel.Emphasize, identityResourcesCreateViewModel.ClaimTypes);
                if(identityResource != null)
                {
                    var identityResourceSelect = new List<SelectListItem>();
                    if (_cache.TryGetValue(CacheKeys.IdentityResourceDisplayNameSelectEntry, out  identityResourceSelect))
                    {
                        _cache.Remove(CacheKeys.IdentityResourceDisplayNameSelectEntry);

                    }
                    return RedirectToAction(nameof(Index));
                }
                else
                {
                    ModelState.AddModelError(String.Empty, "创建失败！请注意输入项是否完整！");
                }
            }
            return View(identityResourcesCreateViewModel);
        }

        private async Task<IdentityServer4.Models.IdentityResource> CreateIdentityResource(string name, string displayName,bool emphasize, List<string> claimTypes)
        {
            var identityResource = new IdentityServer4.Models.IdentityResource(name, displayName, claimTypes);
            identityResource.Emphasize = emphasize;
            _configurationContext.IdentityResources.Add(identityResource.ToEntity());

            try
            {
                await _configurationContext.SaveChangesAsync();
                return identityResource;
            }
            catch (Exception)
            {

                return null;
            }
        }

    public class IdentityResourcesCreateViewModel
    {
        [Required(AllowEmptyStrings = false)]
        [Display(Name = "名称")]
        public string Name { get; set; }

        [Display(Name = "显示名称")]
        public string DisplayName { get; set; }

        [Display(Name = "Emphasize")]
        public bool Emphasize { get; set; }

        [Display(Name = "ClaimTypes")]
        public List<string> ClaimTypes { get; set; }      
    }
```
### 涉及到的问题
如果在IdentityServer中用户必须添加customResource所管的所有的IdentityResource，如customResource有“customClaimType1”“CustomClaimType2”。只添加customClaimType2一个值，则会出现错误IDX10501: Signature validation failed. Unable to match 'kid'。
如何在没有customClaimType1的情况下，也能够正常运行呢？就像email为空，但仍然可以正常运行，只是不获得该值而已。
答案 ：在创建IdentityResource时，需将Emphasize设为True，这样即使UserClaim中只有customClaimType1，也不会出现验证错误。

### 例子
如果客户端的ClientId为mvc4，允许的 Scope = { "ClientWithOpenIDResource" }。那么在创建IdentityResource时的Name需为“ClientWithOpenIDResource”，ClaimTypes 可以为该客户端应用程序的权限。