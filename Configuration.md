## CIF Magento GraphQL base configuration

The AEM CIF Core Components connect to a Magento via GraphQL that has to be configured to access your Magento instance. Follow the steps below to configure the bundle:

1. Configure the generic GraphQL instance

    - Go to http://localhost:4502/system/console/configMgr
    - Look for _CIF GraphQL Client Configuration Factory_
    - Create a child configuration
        - Keep the `default` service identifier or set something custom. Make sure to use the same value in step 2) below.
        - For `GraphQL Service URL` enter the URL of your Magento GraphQL endpoint (usually `https://hostname/graphql`)
        - With `Default HTTP method` you can define whether the underlying HTTP client will send GET or POST requests. Starting with version 2.3.2, Magento supports and can cache some GraphQL queries when using GET. The default method can be overriden in the Sling models, and GraphQL mutations should always be sent with POST requests.
        - If you use this project together with the [AEM Commerce connector for Magento](https://github.com/adobe/commerce-cif-connector) this has to be configured only once.
        - Starting with version `1.4.0` of the GraphQL client, you can also configure some [GraphQL caching](https://github.com/adobe/commerce-cif-graphql-client#caching). Make sure you read our [GraphQL caching recommendations](#graphql-caching-recommendations) section to understand how caching can be configured.

2. Create a cloud service configuration for Magento

    The connection to your Magento instance is using the Sling Context-Aware configuration mechanism. You can read the [official documentation](https://sling.apache.org/documentation/bundles/context-aware-configuration/context-aware-configuration.html) for more details

    - In AEM go to Tools -> General -> Configuration Browser (or http://localhost:4502/libs/granite/configurations/content/view.html/conf)
    - Create a configuration
        - Give it any name you wish
        - Check the Cloud Configurations capability (this is essential since the connector configuration will make use of this capability)
    - Go to - In AEM go to Tools -> General -> Configuration Browser (or http://localhost:4502/libs/granite/configurations/content/view.html/conf)
    - You'll find the configuration created in the previous step there. Click on it and click 'Create configuration'
    - All the fields are required:
        - For `Commerce provider` choose `magento-graphql`
        - For `Root category id` enter the ID of the Magento root category you want to define as the root
        - For `Magento store view` enter the code of the Magento store view that you want to use
        - For `Magento Endpoint (client-side)` enter `/magento/graphql` if you did not change the default Dispatcher config. This value must be in sync with the rewriting configured for https://github.com/adobe/aem-core-cif-components/tree/master/dispatcher
        - For `Catalog identifier` select the ID of the connector instance you created in the previous step
        - For `Graphql client` select the GraphQL client you created at step 1

3. Link your AEM site with the GraphQL client instance

    - In the Sites console, navigate to your website's root page.
    - Open the page properties and go to the `Advanced` tab.
    - In the `Configuration` section select the configuration you created at step 2

## Multi store / site configuration

The AEM CIF Core Components can be used on multiple AEM site structures and the underlying GraphQL client implementation can connect to different Magento stores / store views. The recommended setup is to use a 1:1 relationship between AEM site and Magento store view. Without the following configuration, the GraphQL client does not send any store view code and the default store view will be used. To connect an AEM site and AEM CIF Core Components so too to a dedicated store view follow the steps below:

1. Configure multiple stores & store views according to the pattern described in [Magento Websites, Stores & Views](https://docs.magento.com/m2/ce/user_guide/stores/websites-stores-views.html)

2. Configure base AEM CIF Core Components connection to a Magento as described above

3. Create a child configuration following these steps:

    - In AEM go to Tools -> General -> Configuration Browser (or http://localhost:4502/libs/granite/configurations/content/view.html/conf)
    - Select the base configuration you created
    - Create a new configuration using the steps described at point 2 above

    This new configuration will be created as a child configuration of the base one. You can now go to Tools -> General -> Configuration Browser (or http://localhost:4502/libs/granite/configurations/content/view.html/conf) and create the configuration settings.

4. Assign the child configuration to an AEM site

    - Go to AEM Sites console http://localhost:4502/sites.html/
    - Navigate to the region or language root of your site structure e.g. /content/venia/us _or_ /content/venia/us/en for the Venia sample page
    - Select the page and open page properties
    - Select the Advanced tab
    - In the `Configuration` section select the configuration you created at step 2

More details

This config is inherit to sub pages and might be overwritten at sub page level. Repeat step 3 for every AEM page you would like to assign to a dedicated store view.

## Multi catalog page template configuration

The AEM CIF Core Components in combination with the reference project created by the [CIF Project Archetype](https://github.com/adobe/aem-cif-project-archetype) support the setup of multiple template pages for category and product detail pages. This allows authors to use individual template pages for dedicated categories or have specialized product detail pages for certain products they would like to promote.

To use this feature, AEM CIF Core Components provide a Servlet filter which is transparent on page URL generation and internally redirects page rendering to the specific category/product page if configured for the requested category/product or fall back to the default template.

The configuration consists only of 1 step:

1. Configure “CIF page filter configuration“ in the OSGI console for your site structure. The filter must match the path of the default category & product pages of your site. Regex can be used, for example for the Venia demo: `/content/venia/.*?/(category-page|product-page)`. If the project is generated by the CIF Project Archetype this configuration is already provided.

After that the AEM authors can use this feature start creating specialised category & product pages. These pages must be created always as child pages of the corresponding default category or product pages of the site.

Dedicated product pages have to be created as subpages of the main default product page. One the specialised product page open properties view and select the products for which this page will be used. Build up the product page template as based on project needs. The pattern applies to category page templates. These have to be created as child pages of the main default category page. On the page properties view and select the categories for which this template page will be applied.

## Configuring and customising product and category pages URLs

Starting with version > `0.10.0`, we have introduced the `UrlProvider` OSGi service to configure and let users customise the URLs of product and category pages. You MUST configure an instance of that service in the OSGi console. Look for the "CIF URL Provider configuration" configuration, and configure the service as described below. Note that the sampledata folder in the AEM Archetype project provides [an example configuration](https://github.com/adobe/aem-cif-project-archetype/blob/master/src/main/archetype/samplecontent/src/main/content/jcr_root/apps/__appsFolderName__/config/com.adobe.cq.commerce.core.components.internal.services.UrlProviderImpl.config) for this service.

With version > `1.0.0`, the URL templates variables can either be declared as `${var}` or `{{var}}`. Projects deployed on AEM as a Cloud Service must use the new `{{var}}` format.

### Product page URL template

This configures the URLs of the product pages with the following properties:
* **Product URL template**: defines the format of URLs with a set of placeholders. The default value is `{{page}}.{{url_key}}.html#{{variant_sku}}`, which ends up generating URLs like for example `/content/venia/us/en/products/product-page.chaz-kangeroo-hoodie.html#MH01-M-Orange` where
  * `{{page}}` was replaced by `/content/venia/us/en/products/product-page`
  * `{{url_key}}` was replaced by Magento's `url_key` property of the product, here `chaz-kangeroo-hoodie`
  * `{{variant_sku}}` was replaced by the currently selected variant, here `MH01-M-Orange`
* **Product identifier location**: defines the location of the identifier that will be used to fetch the product data. The default value is `SELECTOR`, the other possible value is `SUFFIX`. With the previous example URL, this means the identifier `chaz-kangeroo-hoodie` will be used to fetch the product data.
* **Product identifier type**: defines the type of the identifier to be used when fetching the product data. The default value is `URL_KEY`, the other possible value is `SKU`. With the previous example URL, this means that the product data will be fetched with a Magento GraphQL filter like `filter:{url_key:{eq:"chaz-kangeroo-hoodie"}}`.

### Category page URL template

This configures the URLs of the category pages with the following properties:
* **Category URL template**: defines the format of URLs with a set of placeholders. The default value is `{{page}}.{{id}}.html`, which ends up generating URLs like for example `/content/venia/us/en/products/category-page.3.html` where
  * `{{page}}` was replaced by `/content/venia/us/en/products/category-page`
  * `{{id}}` was replaced by Magento's `id` property of the category, here `3`
* **Category identifier location**: defines the location of the identifier that will be used to fetch the product data. The default value is `SELECTOR`, the other possible value is `SUFFIX`. With the previous example URL, this means the identifier `3` will be used to fetch the product data.
* **Category identifier type**: defines the type of the identifier to be used when fetching the product data. The default value and currently only supported value is `ID`. With the previous example URL, this means that the category data will be fetched with a Magento GraphQL filter like `category(id:3)`.

It is possible to add custom properties for each template, as long as the corresponding data is being set by the components using the `UrlProvider`. Check for example the code of the `ProductListItemImpl` class to find out how this is implemented.

It is also possible to replace the `UrlProvider` service with a completely custom OSGi service. In this case, one must implement the `UrlProvider` interface and register it with a higher service ranking in order to replace the default implementation.

### Using Sling Mappings

In addition to the `UrlProvider`, it is also possible to configure [Sling Mappings](https://sling.apache.org/documentation/the-sling-engine/mappings-for-resource-resolution.html) in order to rewrite and process URLs. The AEM Archetype project also provides [an example configuration](https://github.com/adobe/aem-cif-project-archetype/tree/master/src/main/archetype/samplecontent/src/main/content/jcr_root/etc/map.publish) to configure some Sling Mappings for port 4503 (publish) and 80 (dispatcher). To activate the mappings, simply rename the folder to `/etc/map`, and set the port number(s) to match your AEM instance. 

Note that the Sling Mappings examples of the sample content assume that the category URL template is defined on the AEM publish instance as `{{page}}.{{id}}.html/{{url_path}}`. The suffix `/{{url_path}}` also works on an author instance except in the "Preview" feature in the AEM editor.

## Sanitizing Product Description HTML

Our components sanitize HTML that is retrieved via GraphQL to prevent cross-site scripting (XSS) attacks.
This is done using `XSSAPI` provided by Apache Sling which needs to be configured according to your needs if you want to use
extensive HTML in your product descriptions. You can find more details at https://helpx.adobe.com/experience-manager/6-5/sites/developing/using/security.html.

Every time the XSS library filters forbidden syntax from your product description, it will post an _INFO_ log message similar to:

```
*INFO* GET /content/venia/us/en/products/product-page.sku.html HTTP/1.1 org.apache.sling.xss.impl.HtmlToHtmlContentContext AntiSamy warning: The div tag had a style attribute, "border&#45;bottom&#45;right&#45;radius", that could not be allowed for security reasons.
```

To prevent those log messages either allow the filtered syntax in your AntiSamy configuration, remove it from your product description or raise the log level above _INFO_.

## GraphQL caching recommendations

Starting with version `1.4.0` of the GraphQL client, you can also configure some [GraphQL caching](https://github.com/adobe/commerce-cif-graphql-client#caching). For the CIF components, caching is configured on a component basis, so it is possible to control if (and how long) GraphQL requests/responses are being cached for each component. It is also possible to define the caching behaviour for OSGi services using the GraphQL client.

Once configured for a given component, the cache starts storing GraphQL queries and responses as defined by each cache configuration entry. The size of the cache and the caching duration of each entry is to be defined on a project basis, depending for example on how often the catalog data might change, how critical it is that a component always displays the latest possible data, etc. Note that there isn't any cache invalidation, so be careful when setting the cache durations.

Before the client sends a GraphQL request, it will check if that **exact** same GraphQL request is already cached and will possibly return the cached response. To match, the GraphQL request MUST exactly match, that is, the query, operation name (if any), variables (if any) MUST all be equal to the cached request, and also all custom HTTP headers that might be set MUST also be the same. For example, the Magento `Store` header MUST match.

We recommend that you at least configure some caching for the OSGi service that fetches all the available aggregations/facets values displayed on the product search and category pages. These values typically only change when a new attribute is for example added to products, so the duration for this cache entry can be "large" if the set of product attributes does not change often. While this is project specific, we recommend values of a few minutes in project development phases, and a few hours on stable production systems. This is typically configured with the following cache entry:

`com.adobe.cq.commerce.core.search.services.SearchFilterService:true:10:3600`

When configuring caching for components, the cache name must be the name of the **proxy** components that you define in your project and **not** the name of the CIF components directly. We for example recommend that you set some caching for the navigation component because it sends the same GraphQL query on all pages. In this case, the cache entry would be typically set to:

`venia/components/structure/navigation:true:10:600`

when considering the `Venia` sample data of the CIF archetype. Note the use of the component proxy name `venia/components/structure/navigation`, and **not** the name of the CIF navigation component (`core/cif/components/structure/navigation/v1/navigation`).

Caching for other components should be defined on a project basis, usually in coordination with caching configured at the Dispatcher level. Remember that there isn't any cache invalidation, so caching duration should be carefully set. There isn't any "one size fits all" values that would match all possible projects and use cases. Make sure that you define a caching strategy at the project level that best matches the requirements of your project.

## Dispatcher caching recommendations

Caching in the [AEM Dispatcher](https://docs.adobe.com/content/help/en/experience-manager-dispatcher/using/dispatcher.html) usually relies on invalidation techniques that ensure that any content changed in AEM is properly updated in the Dispatcher. This is a core feature of the AEM Dispatcher caching strategy.

In addition to "pure" CMS content, with CIF a page can typically display commerce data that is dynamically fetched from Magento via GraphQL. While the page structure itself might never change, the commerce content might change, for example if some product data (name, price, etc) changes in Magento. However there isn't yet any support in Magento and AEM to ensure that AEM pages containing dynamic commerce data will be updated in the AEM Dispatcher upon changes in Magento.

To make sure that CIF pages can be cached for a limited amount of time in the AEM dispatcher, we hence recommend the use of [Time Based Cache Invalidation](https://docs.adobe.com/content/help/en/experience-manager-dispatcher/using/configuring/dispatcher-configuration.html#configuring-time-based-cache-invalidation-enablettl) (also known as TTL-based caching) when caching CIF pages in the AEM Dispatcher. This feature is configured in AEM with the extra [ACS AEM Commons](https://adobe-consulting-services.github.io/acs-aem-commons/) package.

With TTL-based caching, a developer typically defines one or multiple caching durations for selected AEM pages. This ensures that CIF pages are only cached in the AEM dispatcher up to the configured duration, and that the content will be frequently updated. We do not recommend any caching duration, this is of course business specific, and must be a trade-off between the performance gain of caching vs. the maximum acceptable duration during which stale data can be displayed.

Note that while server-side data may be cached by the AEM dispatcher, some CIF components like the `product`, `productlist`, and `searchresults` components typically always refetch products prices in a client-side browser request when the page is loaded. This ensures that crucial dynamic content is always refetched on page load.