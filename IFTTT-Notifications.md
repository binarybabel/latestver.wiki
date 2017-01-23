**You can use IFTTT to trigger automated actions when Latestver catalog items are updated to new versions.**

  * Receive notifications via Slack/Email
  * Start builds or CI deployments

## Step 1 - Determine the catalog item identifier

Review the catalog at https://lv.binarybabel.org/catalog. The identifier for each item is `NAME:TAG`, for example `rails:latest`.

## Step 2 - Create an Applet at IFTTT

**Create an account (or login) at https://ifttt.com**

![](https://raw.githubusercontent.com/wiki/binarybabel/latestver/img/IFTTT-1.png)

**Click the `New Applet` button**

![](https://raw.githubusercontent.com/wiki/binarybabel/latestver/img/IFTTT-3.png)

**Click the `+this` link text**

![](https://raw.githubusercontent.com/wiki/binarybabel/latestver/img/IFTTT-4.png)

**Select the `Feed` service**

![](https://raw.githubusercontent.com/wiki/binarybabel/latestver/img/IFTTT-5.png)

**Select the `New feed items matches` trigger**

![](https://raw.githubusercontent.com/wiki/binarybabel/latestver/img/IFTTT-6.png)

**Use the catalog identifier for the `Keyword`**

![](https://raw.githubusercontent.com/wiki/binarybabel/latestver/img/IFTTT-KEY.png)

**Use the following url for the `Feed`**

```
https://lv.binarybabel.org/log.rss
```

![](https://raw.githubusercontent.com/wiki/binarybabel/latestver/img/IFTTT-URL.png)

**Create the trigger and customize action**

![](https://raw.githubusercontent.com/wiki/binarybabel/latestver/img/IFTTT-8.png)

* Select your desired `+that` action.
* There may be customizable output fields depending on the type...
* Take a look at the RSS feed url in your browser to see what kind of content is in each field.

## Done

That's it. When the **Latestver** catalog is updated your IFTTT applet will be triggered.