* Create reusable content for the message body of email templates.

![](https://docs.servicenow.com/bundle/jakarta-servicenow-platform/page/administer/notification/image/email-layout-overview.png)

* Ensure all email notifications have a consistent layout such as always displaying a header, body, and footer.

* Display static content on all email notifications such as a company logo or a background.

* Declare inline styles available for use in the message body of an email template such as setting a text font, size, and color.

* Provide users with links to common response actions such as unsubscribe from a notification or manage notification preferences.

* While email layouts can display dynamic content such as running a mail script, ServiceNow recommends limiting email layouts to static content and using email templates to display dynamic content. 

* Limiting email layouts to static content allows you to re-use them in more use cases.

* Email layouts insert HTML elements into the message body of email templates.

* Any style elements you define in the email layout are available to the email template. 

* Email layouts support style sheets in these formats.

* Internal style sheets defined within a <style> element.

* Inline styles within a style attribute.

### Create an email layout
System Policy > Email > Layouts.
* Name	        Specify a unique name for the record.
* Application	Lists the parent application to which this record belongs.
* Description	Specify an optional description of the layout.
* Advanced	Select whether to display the Advanced Layout field.
* Layout	
Use the inline editor to add HTML elements. 
The system displays HTML from this field in the body of any email template that uses the layout. 
Include notification variables to show content from the related record. 
For more information notification variables see Notification variables.

* Advanced Layout	
Use this field to manually enter HTML code. 
The system displays HTML from this field in the body of any email template that uses the layout.

* Navigate to System Policy > Email > Templates. 
* The system displays the list of existing email templates.
* Select the email template which you want to use an email layout.

* In Email layout, select the email layout you want to use to format the body of email messages.
