Need to pull in Methode content to your special standalone project? Have no fear! Our [apps generator](https://github.com/BostonGlobe/slush-globeapp) has the ability to easily fetch that content. However, you may find yourself needing to go into the actual Methode files to create, edit, or slot photos in with story content.

#### Contents:
- [When to use Methode](#when-to-use-methode)
- [Accessing Methode](#accessing-methode)
- [Searching for an existing file](#searching-for-an-existing-file)
- [Editing a file](#editing-a-file)
- [Making a new story file](#making-a-new-story-file)
- [Copying over story content](#copying-over-story-content)
- [Searching for a topic plan](#searching-for-a-topic-plan)
- [Slotting photos](#slotting-photos)
- [Production workflow](#production-workflow): **a step-by-step on successful edit and development flow**
- [Fetching methode in apps](#fetching-methode-in-apps)
- [Troubleshooting](#troubleshooting)

***

## When to use Methode
Generally, we use Methode for long-forms and other special projects that are word-heavy and written like a traditional news article. It is also useful for straightforward photo essays. If your project only needs smaller chunks of organized content, use a [google doc with our fetch-google process](using-a-google-doc-with-apps). Here are some example projects that used Methode as a CMS:
- [Clash in the name of care](https://apps.bostonglobe.com/spotlight/clash-in-the-name-of-care/story/)
- [The life and times of Strider Wolf](https://apps.bostonglobe.com/graphics/2015/11/strider/)
- [The desperate and the dead](https://apps.bostonglobe.com/spotlight/the-desperate-and-the-dead/series/police-confrontations)
- [Iron will](https://apps.bostonglobe.com/graphics/2016/11/mountain-climber)

***

## Accessing Methode
You can access Methode through a virtual machine. Go to [xen.globe.com](http://xen.globe.com) and log in using your Globe credentials (username is `firstname.lastname`). If this is your first time accessing this site, you'll be prompted to download Citrix.
![Citrix login screen](https://i.imgur.com/brogw7B.png)

You'll see a screen with a desktop to access. You may have more than one depending on your permissions. Click one of them to access. It should open up a desktop screen via your Citrix app.
![Citrix login screen](https://i.imgur.com/aoxmqHe.png)
![Citrix viewer](https://i.imgur.com/M2ppVIi.png)

Click on the Methode app on your desktop. Your login credentials for this are the same as your Globe credentials (username is `lastname`).

***

## Searching for an existing file
To search for an existing story file, first make sure you know the file name or slug. Click on the magnifying glass in your toolbar. A dialog box will appear, prompting you to enter search credentials. In the filename field, enter the file name of your story. **Be sure to include the .xml file extension or the search will turn up empty.**

The file should appear in a results box on the right of your screen. To open it, right click the file and select `edit`. You can also use the edit icon above the file in the query results toolbar.

**Pro-tip**: If your file happens to be very old, select the `Purge` option in the `Archives` section of the new Methode query dialog box.

![Search a file](http://i.imgur.com/y0ikATO.gif)

***

## Editing a file
**Note:** If the file is open by someone else, it will be locked and only *readable* by you. You have to wait until that person is out of the file to edit. **Unless otherwise instructed, do NOT edit a file that is being prepared for print or a regular Globe article template.** You should only be [copying over that file](#copying-over-story-content) to your special apps file. Please review the [production workflow](#production-workflow) for instructions.

With your file open, use the dropdown menu in the top left (just below the toolbar) that is oh-so-clearly labelled `--- None ---` and select `BostonGlobe.com`. This changes the *channel* you are on and give you more relevant options in your story view. **Be sure to click outside of the select dropdown before you scroll or you'll just change the channel.**

In the top menu, go click `View > Tags`. This will make all relevant xml tags (paragraph separations, subheds, etc) visible to you.

You can now go forth and edit your file. Hitting enter will give you a new paragraph.

To save the file, go to `File > Save` or use `cmd + s`. If you are fetching this file locally while editing, you'll need to exit the file before the new changes will show up in your next fetch.

![Edit a file](http://i.imgur.com/MQcTTKU.gif)

**Note:** You may see some red highlighted text in the file with the words `cq` next to it. Those are notes for copy editors so they can fact-check. Our apps fetch process automatically strips these so no need to clean the file of those.

**Advanced:** If you would like to add in other XML tags to the file, you can do that through the tag window. Go to `View > Tag Window`. To insert, put your cursor in the story where you would like to insert and then double click the appropriate tag from the tag window. You will then have to update `fetch-methode` to match and replace it with an html element.

***

## Making a new story file
To make a new story file, select `File > New > Story` from the Methode toolbar. A New Story dialog will appear.

Select `BostonGlobe.com` from the channel dropdown. Then, select the section you'd like the story to live in. In the end, it doesn't really matter where it lives, but for organization purposes, try and slot it in the appropriate section.

Make sure the `story.xml` option is selected in the `Templates` menu on the right. Then hit the `Create` button.

Name your file in the file name area (no need to add a description). The file extension should default to `xml`, but be sure to check that it's selected. Hit the `Save As` button and a new story file with dummy copy should open up.

![Make a new story](http://i.imgur.com/N2WHHCJ.gif)

***

## Copying over story content
As noted in the [production workflow](#production-workflow), you should be copying over existing story content to your own special apps file. To do this, make sure you know where the original copy lives and that you've created a new file to transfer content.

Open up the file with the original copy. Make sure the channel is set to `BostonGlobe.com` and that you're viewing tags. Scroll down to where the copy starts. Just before the first paragraph, there is an xml tag called `content`. Double-clicking that tag will select everything within the body (including any slotted photos). Copy this (`Edit > Copy` or `cmd + c`). **Be very careful not to muck with anything beyond copying in the original file.**

Open up your new file you made. Make sure the channel is set to `BostonGlobe.com` and that you're viewing tags. Go to the same area that you copied from in the original file. Double-click content and paste (`Edit > Paste` or `cmd + v`). Save your file so the changes can be reflected when you fetch to your local environment again.

![Copy file contents](http://i.imgur.com/ANHUhxk.gif)

***

## Searching for a topic plan
Many times you will only know a story slug or you may need to find the photos that have been associated with a story.

To search for a topic plan, click the magnifying glass in the toolbar (like you would to search for a story file). In the New Methode query dialog box, enter the slug name in the `Containing` field and hit `Ok`. The topic plan should appear in a query box on the right and will have the `pkg` extension. Right click it and select `Edit` to open it.

Stories are available under the expandable plus button.

Photos can be found by clicking on those 2 tiny downward-facing chevrons directly underneath the topic description (so intuitive, right??)

![Search for a topic](http://i.imgur.com/E7Oc2fk.gif)

If you don't know the slug name, but know what day a story is releasing (in print), you can find it in the `Topics` tab at the bottom of your window. View topics one day at a time by hitting the 1 calendar icon in the center of the topics toolbar. Then use the left and right arrows to the right to navigate through the days. Once you've found your topic, right click it and select `Edit`.

![Search for a topic](http://i.imgur.com/tAyqfPn.gif)

***

## Slotting photos
Photos are slotted by simply dragging and dropping into your story. You can find your photos in a topic plan or by searching for the file in Methode search.

Open your story and put your cursor in the area where you would like the photo to go. Drag your photo over. Select `Insert Web Images`. A dialog box will appear asking what type of photo you would like to slot; select the `Inline Photo (Full Width) from the dropdown menu. And voila! you should have a photo slotted.

You can now edit captions and credits.

If you would like to delete a photo, double-click the `inline-photo` xml tag and hit delete.

If you would like to move a photo, double-click the `inline photo` xml tag and cut (`Edit > Cut` or `cmd + x`) and then paste (`Edit > Paste` or `cmd + v`) in the new spot.

![Slot an image](http://i.imgur.com/ORCalUB.gif)
![Slot an image](http://i.imgur.com/CQV3ZY9.gif)

***

## Production workflow
1. [Make a new story](#making-a-new-story-file) with a unique name (It's a good idea to prepend your files with `BGCOM` so it's not mixed up with anything else. e.g. `BGCOM-refugees.xml`). If this story has multiple parts/releases, keep the same file name with the addition of numbers at the end (e.g. `BGCOM-refugees-1.xml`, `BGCOM-refugees-2.xml`, `BGCOM-refugees-3.xml`); also be sure to save those files in the same directory. Let your copy editor on your project know the file names.
2. [Copy over the content](#copying-over-story-content) from the print file into your file. **Note:** Wait until the final copy edits are finished to move the story over so your copy editor doesn't have to make adjustments in 2 files (and so you can copy over the entire body wholesale instead of only the changed parts). If you need to, use dummy copy while you're are developing your design.
3. [Slot in any needed photos](#slotting-photos).
4. Save your file.
5. Close your file so the changes are reflected. If you'd like to view your xml on our prdedit server, go to `prdedit.bostonglobe.com/Page/[File Path]/[filename.xml]` (e.g. [prdedit.bostonglobe.com/Page/Boston/Content/Metro/Advance/Stories/BGCOM-lacey-5.xml](prdedit.bostonglobe.com/Page/Boston/Content/Metro/Advance/Stories/BGCOM-lacey-5.xml))

***

## Fetching methode in apps
To fetch, [use the instructions in our apps readme](https://github.com/BostonGlobe/slush-globeapp/blob/master/templates/default/README.md#methode).

If you are unsure of your story's path, you can find it on the top of the toolbar of Methode when your story is open. The path for the below example would be `Boston/Content/Metro/Stories/just-testing-this.xml`

![Story path](https://i.imgur.com/4FupKJe.png)

***

## Troubleshooting
**I'm having trouble opening Methode** or **I don't see the same options in my Methode as the examples above**

This may be a permissions issue. Fill out a JIRA ticket for OPS to resolve.


**I get an error when I try and fetch methode**

It's likely an error in the story xml. Make sure you've only copied over the story `content` tag and not the entire file. If all else fails, make a new story file and copy over again.


**When I fetch a methode file with images, one or more are showing as broken in my local environment**

When you fetched, you probably got an error that said something like `unexpected MIME type`. It is likely the image file name isn't correctly named. If there are any spaces or weird characters in the image file name, you'll need to rename the file name in Methode (or ask photo to do it).

* **Bad file name:** `refugees 24 inside(finalfile).jpg`

* **Good file name:** `refugees-24-inside-final.jpg`


**I'm getting a parsing error when I try to push my apps project to prod**

One of the most common issues with Methode is dumb quotes `' "` used in an alt tag. This will terminate your alt tag string prematurely, causing an error (which is usually only discovered when you try to push to dev and not in your local environment). Go in your Methode file, find the offending picture's caption, and change the dumb quote to a smart quote `’ ”`