Table of Contents
=================
* [List of custom components](#list-of-custom-components)
  * [Guided Selling](#guided-selling)
  * [Custom Assets](#custom-assets)
  * [Custom Layouts](#custom-layouts)
  * [Page Types](#page-types)
* [Enhancements](#enhancements)

## List of custom components
### Guided Selling
[Demonstration](https://youtu.be/q4EhHX2ta2c)
#### Guided Sell Assets
* Answer - The value of the attribute to filter on. You should know the filter value upfront, use '|' sign for multiple values. Values are case sensitive.
#### Guided Sell Layouts
* Form - Starting point for the Guided Selling page. It has an optional category id field, to only search within this category
* Question - The attribute to filter on, add new filter attributes in the json in the enum. TBD: select multiple values & Background image
 
### Custom Assets
* Classified Products - Products will be displayed in tile format based on the selected classification category of the products
* Dark Scene - Component with dark background _Custom - Story_ layout for parallax effect
* End Scene - Footer component for _Custom - Story_ layout for parallax effect
* Image with Hotspot - Allows an image to specify a spot to display product image, price and link to product detail page
* Image With Text - Component that includes overlay text with styles and specific vertical & horizontal position
* Image Tile - Component to just insert an image without any text required
* HTML Code - Allows inject of raw HTML code
* Light Scene - Component with light background for _Custom - Story_ layout for parallax effect
* Main Banner - Banner with overlay text where alignment (left, middle, right) can be specified
* Main Banner with multiple links - Banner with overlay text where alignment (left, middle, right) can be specified and multiple box links
* Markup - Uses TinyMCE for rich text formatting such as font alignments and colours
* Searchable Rich Text - Text component that allows content to be included in search index
* Title Scene - Header component for _Custom - Story_ layout for parallax effect
* Video - Renders a video from a MP4 url to be specified with an overlay link button
* Youtube Video - Renders a video based on YouTube embed id
* [Vimeo Video](#vimeo-video-component)

### Custom Layouts
* Custom - 1 Row Full Width - Layout to fill up entire screen width
* Custom - Story - Layout for parallax effect
* Custom Style Layout - Layout that allows background colour and spacing to be defined
* Display Top Visible Component - Only display the top visible component. This can be used to display a default component if other components that use targeting are not triggered.
* Weather-based Layout - Layout which reads current temperature from location of browser and allows components to be included based on the temperature settings.

### Page Types
* Full Width Layout - Allows banner to occupy entire width of page
* Store Page with regions - Contains 3 regions (top, main, bottom)
* Store Detail Page - Store detail page with 3 regions with components defined in respective region

## Enhancements
* Home Page - If a page has the id defined as **homepage**, it will be used as the default page when it is published such that user will be redirected to when clicking on Storefront in BM
* Category Page - If a page is named with the following convention **clp-**_categoryId_, it will act as the page for the respective _categoryId_ specified on the storefront catalog

## Custom Components Details
* #### Vimeo Video Component
Enables you to place a page wide video on your layout/page and has a number of options to configure such as autoplay, sound, controls (play/pause button) but also the ability to display up to 3 buttons (you can define position - left/middle/right - as well as border colour and button text. Finally you can also configure when the buttons should display - starting with 1 second up to 10 seconds after the video starts playing) that link to something of your preference so you can make the video actionable. Minimum need to configure is an ID. This requires the video ID from Vimeo such as "342333493" which comes from this URL https://vimeo.com/video/342333493.