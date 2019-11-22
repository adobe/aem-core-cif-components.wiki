# Setup
* Please setup Braintree on your Magento instance as described in https://docs.magento.com/m2/ce/user_guide/payment/braintree.html. Both credit cards and PayPal are supported by the checkout component.
* To test the component, please follow these steps:
   * Credit cards: https://developers.braintreepayments.com/guides/credit-cards/testing-go-live/node
   * PayPal: https://developers.braintreepayments.com/guides/paypal/testing-go-live/node
* For more information about the Magento Braintree payment flow via GraphQL, please visit https://devdocs.magento.com/guides/v2.3/graphql/payment-methods/braintree.html.

# Limitations
* Since Magento GraphQL does not support registered shoppers yet, the Braintree Vault feature cannot be used. This means that payment methods are not stored. It's not possible to view the entered payment method, after submitting the payment form during the checkout.
* 3D Secure for credit cart payments is not supported yet.