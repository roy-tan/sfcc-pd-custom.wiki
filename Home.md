Table of Contents
=================
* [List of custom components](#list-of-custom-components)
  * [Guided Sell Assets](#guided-sell-assets)
  * [Guided Sell Layouts](#guided-sell-layouts)
  * [Custom Assets](#custom-assets)
  * [Custom Layouts](#custom-layouts)
* [Enhancements](#enhancements)

## List of custom components
### Guided Sell Assets
* Answer
* Submit
### Guided Sell Layouts
* Form
* Question
 
### Custom Assets
* Classified Products
<br>Products will be displayed in tile format based on the selected classification category of the products
* Dark Scene
<br>Component with dark background _Custom - Story_ layout for parallax effect
* End Scene
<br>Footer component for _Custom - Story_ layout for parallax effect
* Image with Hotspot
<br>Allow a image to specify a spot to show product image and price
* HTML Code
<br>Allows inject of raw HTML code
* Light Scene
<br>Component with light background for _Custom - Story_ layout for parallax effect
* Main Banner
<br>Main banner with overlay text where alignment (left, middle, right) can be specified
* Main Banner with multiple links
<br>Main banner with overlay text where alignment (left, middle, right) can be specified and multiple box links
* Title Scene
<br>Header component for _Custom - Story_ layout for parallax effect
* Video
<br>Allows a MP4 url to be specified with an overlay link button
* Youtube Video
<br>Allows a YouTube embed id to be specified
* [Vimeo Video](#vimeo-video-component)

### Custom Layouts
* Custom - 1 Row Full Width
<br> Layout to fill up entire screen width
* Custom - Story
<br> Layout for parallax effect
* Display Top Visible Component
<br>Only display the top visible component. This can be used to display a default component if other components that use targeting are not triggered.
* Weather-based Layout
<br>Layout which reads current temperature from location of browser and allows components to be included based on the temperature settings.

## Enhancements
* Home Page - If a page has the id defined as **homepage**, it will be used as the default page when it is published such that user will be redirected to when clicking on Storefront in BM
* Category Page - If a page is named with the following convention **clp-**_categoryId_, it will act as the page for the respective _categoryId_ specified on the storefront catalog

## Custom Components Details
* ### Vimeo Video Component
Enables you to place a page wide video on your layout/page and has a number of options to configure such as autoplay, sound, controls (play/pause button) but also the ability to display up to 3 buttons (you can define position - left/middle/right - as well as border colour and button text. Finally you can also configure when the buttons should display - starting with 1 second up to 10 seconds after the video starts playing) that link to something of your preference so you can make the video actionable. Minimum need to configure is an ID. This requires the video ID from Vimeo such as "342333493" which comes from this URL https://vimeo.com/video/342333493.