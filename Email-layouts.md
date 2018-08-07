Create reusable content for the message body of email templates.

![](https://docs.servicenow.com/bundle/jakarta-servicenow-platform/page/administer/notification/image/email-layout-overview.png)

Ensure all email notifications have a consistent layout such as always displaying a header, body, and footer.

Display static content on all email notifications such as a company logo or a background.

Declare inline styles available for use in the message body of an email template such as setting a text font, size, and color.

Provide users with links to common response actions such as unsubscribe from a notification or manage notification preferences.

While email layouts can display dynamic content such as running a mail script, ServiceNow recommends limiting email layouts to static content and using email templates to display dynamic content. 

Limiting email layouts to static content allows you to re-use them in more use cases.

Email layouts insert HTML elements into the message body of email templates.

Any style elements you define in the email layout are available to the email template. 

Email layouts support style sheets in these formats.

Internal style sheets defined within a <style> element.

Inline styles within a style attribute.

