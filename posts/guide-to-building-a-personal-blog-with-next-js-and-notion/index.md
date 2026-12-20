---
title: Building a personal blog with Next.js and Notion
slug: guide-to-building-a-personal-blog-with-next-js-and-notion
description: In terms of the concept, we will use Notion as a CMS to manage post information and Next.js to display that information for users, as well as utilizing SSR for improving SEO, security, etc.
date: 2024-06-20
status: published
tags: [notion, CMS, nextjs, SEO]
---

In this article, we will together build the fastest blog for yourself with Next.js and Notion.

# **I. Prerequisites**

[Notion](https://www.notion.so/) is certainly no stranger to everyone. It is an AI-powered workspace that helps users easily plan, take notes, and integrate with many other applications, making it very convenient.

In terms of the idea, we will use Notion as a CMS to manage post information, and Next.js to display that information for users while leveraging SSR to improve SEO and security.

- Knowledge of Next.js
- Personal Notion account

# II. Create a database and access token in Notion

1\. Select a page in Notion to store the database.

2\. Add a new element and choose **Database - Full page**:

![](./img-01.png)

3\. Create the following fields for the database, specifying their type and purpose as follows (these fields are for demo purposes, you can modify them later):

- Title: Already created as **Name**, change it to **Title**
- Tags (Multi-select): Topic tags
- Description (Text): Brief description of the post
- PresentativeMedia (Files & media): To store the featured image for the post
- Slug (Text): Used as the post's URL
- Status (Status): Post status, including **Draft**, **Published**

![](./img-02.png)

4\. Next, you can access [notion-integration](https://www.notion.so/my-integrations) to generate a secret token linked to your personal Notion account, which will be used to create the above database. Remember to select only the Read permission: Read content, as shown in the image below:

![](./img-03.png)

5\. After creating the notion-integration, the next step is to allow this integration to access the database. In the **Connect to** section, choose the integration you just created (I just created **for-show-sample**), as shown in the image below:

![](./img-04.png)

# **III. Create sample records in database**

Based on the created database structure, we will create some sample records as follows. Note that the status of the posts should be changed to Published.

![](./img-05.png)

# IV. Using notion-nextjs-mini-kit

1\. You can follow the instructions to clone and run the NextJs source code on your machine [**here**](https://github.com/transitive-bullshit/notion-nextjs-mini-kit).

2\. As per the installation instructions, you will need to replace 2 environment variables.

```txt
NOTION_TOKEN=
NOTION_DATABASE_ID=
```

With:

- The Notion token is the token generated from [**Step II**](#ii-create-a-database-and-access-token-in-notion).
- To get the database ID from the database we created, simply open the database page in the browser and copy the string as shown in the image.

![](./img-06.png)

3\. Run the NextJs application above and you will see the results as follows

![](./img-07.png)

# V. Create content for the page

1\. Create content for the pages based on the data created in the previous database.

![](./img-08.png)

2\. Publish the posts (select share -> publish)

![](./img-09.png)

3\. Return to our website, click on one of the previous posts to see the results 🎉

![](./img-10.png)

# **VI. Conclusion**

### **References**

- notion-nextjs-mini-kit: [github.com/khaaleoo/notion-nextjs-mini-kit](http://github.com/khaaleoo/notion-nextjs-mini-kit)

On this guide, I have shown you how to quickly create a personal blog using NextJs and Notion as a database. If you have any questions or contributions, please leave a comment below. Thank you everyone.

Happy coding! 🙌🏻
