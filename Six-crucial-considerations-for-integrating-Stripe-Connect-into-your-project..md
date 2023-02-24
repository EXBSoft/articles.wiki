Nearly every online service today handles financial transactions, which necessitates a strong billing system. [Developing](https://exbsoft.com/services) your own billing system can be a challenging task, as it is a critical component that must be both highly reliable and secure, with absolutely no bugs. Otherwise, your users or business may suffer financial losses, which is unacceptable.

![image](https://user-images.githubusercontent.com/126242967/221148214-257d9129-404f-4f1d-b0e4-981830d89403.png)


Integrating Stripe and Stripe Connect is straightforward due to its comprehensive documentation and straightforward yet powerful API. However, newcomers to online payments and e-commerce may encounter issues ([e-commerce challenges](https://exbsoft.com/insight/ecommerce-challenges))and unexpected side effects during the integration process. This article aims to share our lessons learned to help you avoid or overcome such challenges when integrating Stripe Connect for your business.

## 1. Ensure that cards are authorized!

If you associate cards with your users’ accounts or accept card payments, it is critical to ensure that users authorize the cards to prevent fraud and disputes. The card authorization process involves several steps, including requesting basic card details and verifying them with Stripe. However, it is easy for unauthorized individuals to steal or scan a card, potentially breaching your defense. To prevent stolen card usage, enable 3D Secure Purchase Authentication.

You can enable 3D Secure either by configuring Stripe Radar rules to request users’ card authorization or by making it the default method for authorizing cards from the backend while creating payment intent or setup intent objects. This approach will save you time, effort, and money, and also shift the liability for fraud-related cases away from your platform.

## 2. Customizing onboarding can be challenging.

With Stripe Connect, you have the option to outsource user onboarding and verification to Stripe, allowing new users to complete their profiles by filling out forms, or to conduct your own onboarding and verification within the platform. The latter option enables you to customize the process to your liking and avoid displaying Stripe-related information during onboarding and verification. However, despite its allure, customizing onboarding is not easy. It involves dealing with vast amounts of data, considering various use cases, and formatting everything accordingly.

If you opt to handle onboarding and verification yourself, rather than outsourcing it to Stripe, integrating everything into your platform can be difficult. Therefore, before proceeding with a custom onboarding flow, ensure that you have a compelling reason not to use Stripe’s express onboarding flow.

## 3. Prefer using Stripe components instead of charging users from the backend to avoid potential issues.

To ensure proper authorization, payments should be implemented from the client side (such as a mobile app or website) rather than the backend. Using Setup/Payment Intents, you can implement a variety of workflows and track responses in real time as the user pays. While there may be cases where you need to charge a user’s card off-session, this can lead to numerous problems, especially if a malicious card has been added. It is best to avoid charging users from the backend and encourage them to pay on-session. If off-session payments are necessary, ensure that users are able to authorize the payment. For instance, this may be applicable to a simple subscription service.

## 4. Be sure to prepare your system for edge cases.

There are numerous edge cases that can arise during your workflows. For instance, Stripe may conduct fraud prevention checkups and temporarily disable your account, users may not have sufficient funds on their cards, or certain cards may not support 3D secure, among other scenarios. To prevent these issues, it’s important to be prepared for them. Test your integration using Stripe Testing data and listen to webhooks to update the state of user accounts, notifying them of any changes, blocks, or other issues. Additionally, synchronize your code workflows with those of Stripe so that you can inform users of any delays, failed transactions, temporary locks, and so on. For more ideas on this topic, refer to the Development Checklist.

## 5. It’s crucial to handle webhooks properly

Communication with your server via webhooks is a critical component of using Stripe. When something happens with your platform account or your connected accounts, Stripe sends events through webhooks. It’s important to ensure that your platform is highly available and that you enable all relevant webhooks to synchronize data between your server and Stripe. Avoid using polling, which requires unnecessary resources and requests to Stripe. Instead, rely on webhooks and make sure you can reprocess them if something fails on your server.

## 6. Make a decision on payment methods early on.

Stripe provides a variety of payment methods that can seem straightforward at first glance. However, choosing the wrong method can negatively impact your system or disrupt your workflow. For example, using the “destination charges and transfers” feature may appear to be a good idea, but be aware that transferring fee data can result in a negative balance on the connected account if a full refund is issued. You may need to manually transfer funds to the account to balance it at zero. Pay attention to these details, as they can cause confusion or cost you money in the long run.

In conclusion, the above lessons are just a small portion of what you need to know when dealing with online payments and integrating payment processors. Understanding these lessons can save you time, money, and emotional resources while preventing issues from arising. If you have any suggestions or feedback to help improve this article, please feel free to comment or send us an email at [contact@exbsoft.com](mailto:contact@exbsoft.com).