## Category & Policy Category

Categories are specified through the input variables `category` and `policy_category`. If they don't already exist, they will be created; otherwise, they're just left alone.

`category` corresponds to the category assigned to the package being uploaded.

`policy_category` corresponds to the category assigned to the policy, as found in the Policy->General->Category dropdown.

If you don't specify a category when adding a package or a policy, the JSS will assign it the category of "Unknown", which therefore is JSSImporter's behavior as well.