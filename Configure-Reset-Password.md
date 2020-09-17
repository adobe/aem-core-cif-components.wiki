*This feature is available starting with Magento 2.4.0.*

## E-Mail Template

1. Create new E-Mail template at *Marketing -> Communications -> Email Templates*. You can use the sample values below. Make sure the password reset link includes the full path to the password reset page of your AEM publish instance.

    **Name:** `Forgot Password (CIF)`

    **Subject:** `{{trans "Reset your %store_name password" store_name=$store.frontend_name}}`

    **Template Content**
    ```html
    {{template config_path="design/email/header_template"}}

    <p class="greeting">{{trans "%name," name=$customer.name}}</p>
    <p>{{trans "There was recently a request to change the password for your account."}}</p>
    <p>{{trans "If you requested this change, set a new password here:"}}</p>

    <table class="button" width="100%" border="0" cellspacing="0" cellpadding="0">
        <tr>
            <td>
                <table class="inner-wrapper" border="0" cellspacing="0" cellpadding="0" align="center">
                    <tr>
                        <td align="center">
                            <a href="http://localhost:4502/content/venia/us/en/my-account/reset-password.html?token={{var customer.rp_token}}" target="_blank">{{trans "Set a New Password"}}</a>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>

    <p>{{trans "If you did not make this request, you can ignore this email and your password will remain the same."}}</p>

    {{template config_path="design/email/footer_template"}}
    ```

2. Go to *Stores -> Settings -> Configuration -> Customers -> Customer Configuration -> Password Options* and select the newly created template in the "Forgot Email Template" field. Additionally, you might want to set "Password Reset Protection Type" to "None".