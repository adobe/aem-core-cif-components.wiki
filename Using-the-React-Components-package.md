Starting with version 0.6.0 the React Components are part of a standalone npm package that allows developers to use them in their projects built on top of AEM and CIF Connector. 

## Prerequisites

The React components talk directly to the Magento backend, so to avoid CORS issues you have to access the project via the AEM Dispatcher (or any other proxy software).

## Using the root `CommerceApp` component

The React Components package exports a root component called `CommerceApp` which encapsulates all the required contexts that the storefront components need to access the Magento back-end. The `CommerceApp` component needs the following props:

* `uri` - the GraphQL endpoint. Since we want to avoid CORS issues, this endpoint must me local (mapped by your proxy software). This prop is mandatory
* `storeView` - the Magento store view that the React components will use to access the products catalog. If not supplied, the `default` store view would be used.

