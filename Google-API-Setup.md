***Note: This page has been migrated here from it's counterpart at Discord-Self-Bot after its shutdown. It is not actively maintained as Ribbon is not tailored to be self-hosted. However for those who are interested in self-hosting Ribbon this page can get you started on this section.***

# Google API keys

In order to use the `google`, `image`, `youtube`, `weather`, `time` and `translate` commands you will need a Google API key and, for the first two of those, also a Custom Search Engine ID. This guide assumes that you have not created a Google API account at all. 

**Please Note**:

- For the `weather` command please also see [[Darksky API for Weather Command]].
- For the `time` command please also see [[Timezonedb API for Time command]]

Follow these steps to obtain these keys:

## Preparing

1. Open the `.env` file in the `src` folder of the bot's code in a text editor of choice (Recommended [VS Code](https://code.visualstudio.com/download) or [Notepad++](https://notepad-plus-plus.org/download/v7.5.1.html))

2. Open a webbrowser

3. Own a Google account. Either a Google associated account or a gmail account. If you don't have one, make one before continuing.

## Getting a Google API key

1. Visit the [Google API console](https://console.developers.google.com/)
2. Click Credentials
3. Create a new project by clicking create
4. Give your project a name, choose whether you want to receive email updates, agree with the google Terms of Service and click Create.
5. Click Create Credentials and select API key
6. Copy the API key. In `.env` paste behind `googleapikey:`
7. Do not restrict the key. It doesn't work well with Discord if you do.

## Ensuring the proper API's are enabled

1. Go to [the knowledge graph api by clicking here](https://console.developers.google.com/apis/library/kgsearch.googleapis.com) and ensure the API is enabled

2. Go to [the google custom search api by clicking here](https://console.developers.google.com/apis/library/customsearch.googleapis.com/) and ensure the API is enabled

3. Go to [the Youtube Data API by clicking here](https://console.developers.google.com/apis/library/youtube.googleapis.com) and ensure the API is enabled

4. Go to [the Geocoding API by clicking here](https://console.cloud.google.com/apis/library/geocoding-backend.googleapis.com) and ensure the API is enabled

5. Go to [Cloud Translation API by clicking here](https://console.developers.google.com/apis/library/translate.googleapis.com) and ensure the API is enabled

API example when disabled:<br>
![disabled](https://favna.s-ul.eu/krhD2wFR.png)

API example when enabled:<br>
![enabled](https://favna.s-ul.eu/jzX9SAjK.png)

**After this Youtube and Weather commands will work. For Google and Image searching you need to do a few more steps**

---

## Getting Google Custom Search Engine (GCSE)

**I personally recommend you set up two custom search engines, one for images and one for regular searches. The reason for this is because for the image searches you can specify you only want images or even specify image sites such as imgur or deviantart which will refine results. You could however use the same GCSE for both entries in the `.env`**

1. Go to the [Google Custom Search Engine page](https://cse.google.com/cse/all)
2. Click Add
3. In the box for name enter a good name
4. ***(Optional)*** If you are setting up a GCSE for Image Searches you can expand `Advanced Options` and in the box for Schema.org types type `ImageObject` to restrict to only finding images.
5. Click Create
6. Click Control Panel
7. At `Sites to search` ensure it is set to `Search the entire web but emphasize included sites`

![sites to search](https://favna.s-ul.eu/jJnoBY32.png)


8. Click Search Engine ID
9. Copy the ID and paste it in either `imagekey` or `searchkey` depending on which you are setting up
10. ***(Optional)*** If you are setting up your GCSE with which you want to be able to find images make sure you set `Image Search` to on. If you only intend to have 1 GCSE then this will always have to be toggled on.
11. ***(Optional)*** For Image Engine GCSE you could click `Add` under `Sites to Search` and enter a url such as `www.imgur.com` or `www.deviantart.com`. This will prioritize such sites for the results. This is fully optional.