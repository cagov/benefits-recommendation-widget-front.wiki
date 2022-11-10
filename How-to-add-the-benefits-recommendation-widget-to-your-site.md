The benefits recommendation widget provides a small set of recommended benefits and can be integrated into any site:


<img width="835" alt="Screen Shot 2022-09-28 at 4 37 56 PM" src="https://user-images.githubusercontent.com/353360/192906924-24f1c983-e71c-4087-a26c-86649af5b746.png">


## How to integrate the widget code into your site

There are two parts to the benefits recommendation widget:

- The custom element HTML tag
- The javascript

The custom element HTML should be placed wherever in your page you want the widget to appear. It will size itself appropriately and inherit your fonts and basic site styles.

The javascript is small and designed not to interfere with any page rendering activity. It will wait for all other page activity to complete then load and render itself.


## Integration

We recommend integrating by placing the custom element and the script tag on your page:
	
	```
	<cagov-benefits-recs language="en-US"></cagov-benefits-recs>
	<script type="module" async defer src="https://d1c0zaf5iw40ns.cloudfront.net/index.js"></script>
	```

	The language parameter is optional, it will default to US English and will also detect the language of page it is presented on to provide an appropriately translated version (As soon as our translated versions are available).

### Video demonstrating adding widget to a site

<iframe width="560" height="315" src="https://www.youtube.com/embed/9GI_PmDx27I" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>


https://user-images.githubusercontent.com/353360/200969014-c003a0f4-814b-4d40-9f2c-b0e7e45cfe3c.mov

