Overview
--------

This widget can be used individually to store and display an organization's details. It also is used by the Directory widget to display a filterable directory list of people organized by organization and department.

Content Editing
---------------

This widget has the following field available for editing in the Content Tab:

-   **Organization Name**
-   **Organization Address**
-   **Organization Address 2**
-   **Organization City**
-   **Organization State / Province**
-   **Organization Zip/Post Code**
-   **Organization Phone Number**
-   **Organization Fax Number**
-   **Organization Email Address**
-   **Organization Logo**
-   **Organization Main Page:** The field allows you to select a Percussion site page to use as the Organization's main page and link.
-   **Organization Website (External URL only):** This field is used when your Organization has an external web page not managed by Percussion.

![Screenshot of Organization widget content configuration fields](https://help.percussion.com/Assets/community/help.percussion.com/percussion-cm1/manage-content/directory/organization_config.png "organization_config.png")

Layout Editing
--------------

This widget also has a number of Layout configuration properties:

-   **Format of Organization Name:** Select the format of your Organization name as HTML Div, Paragraph, or H1 - H6. The default is H2.
-   **Hide Organization Name**
-   **Hide Organization Address**
-   **Hide Organization Phone Number** *(checked to be hidden by default)*
-   **Hide Organization Fax Number** *(checked to be hidden by default)*
-   **Hide Organization Email Address** *(checked to be hidden by default)*
-   **Hide Organization Logo**
-   **Hide Organization Page**

**![Screenshot of Organization widget Layout configuration options](https://help.percussion.com/Assets/community/help.percussion.com/percussion-cm1/manage-content/directory/organization_layout.png "organization_layout.png")**

The layout configuration options can be used to adjust what content from the widget is printed out to the page. This allows the same item of content to be reused in multiple places yet still editable in one place. For example, you can create and reuse one Shared Organization Asset to display your organization logo in one area of the page header, your organization name in another part of the page header, and your organization address and contact information in the page footer.

Schema.org markup
-----------------

This widget also includes Schema.org markup for improved Search Engine Optimization. Content from this widget gets collected into Schema.org compliant markup and added to the Additional Head Content of the page for search engines to consume.

Here is an example of the JSON data object this widget generates:

![Screenshot of Schema.org markup that the Organization widget generates.](https://help.percussion.com/Assets/community/help.percussion.com/percussion-cm1/manage-content/directory/organization_schema_example.png "organization_schema_example.png")