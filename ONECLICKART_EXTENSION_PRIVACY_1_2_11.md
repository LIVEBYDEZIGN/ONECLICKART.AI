# OneClickArt.AI Chrome extension privacy policy

This policy covers version 1.2.11 of the OneClickArt.AI Chrome extension. It explains what happens when you browse for reference images, generate variations or import artwork into [OneClickArt](https://app.oneclickart.ai/).

## While you browse

The extension uses access to HTTP and HTTPS pages to find eligible images, show controls when you hover and retrieve images from the sites that host them. It checks page addresses locally to decide which controls are available. Hovering alone does not send the image to OneClickArt. The extension does not send your browsing history to OneClickArt.

On Pinterest, when image buttons are enabled, the extension requests statistics from Pinterest for pins that appear as you scroll. It keeps pin IDs, titles, links, image addresses and statistics in the page’s memory for sorting and display. Pinterest receives the requests for pin details. Downloads you choose are saved to your device.

## Your account and settings

Sign in on the OneClickArt website. Chrome includes your existing session cookie with authenticated requests to OneClickArt. The extension detects sign-in and sign-out events and checks which style controls you can use. The account response can include your user ID, email, display name and role. The extension uses the ID to keep pinned styles separate by account. It does not read or store your password.

The extension uses local Chrome storage for the image button setting, model, image count, variation strength, custom prompt, style selections, pinned style previews and style links. It also stores Midjourney import receipts with the tile ID, design code and time to help prevent duplicates. Some settings, including the custom prompt, and import receipts persist across sign-ins on the same Chrome profile.

## When you create or import artwork

- **Generate variations.** Choosing a format on an image or in its right-click menu retrieves the image from its host. The extension converts it locally to a JPEG up to 1,024 pixels on the longest side. It opens or locates your OneClickArt workspace and sends the image, prompt, format, model and image count to start generation. The app uses its generation provider, Kie, to process the request. The extension does not keep a local archive of reference images.
- **Use shared styles.** The side panel loads the style library from OneClickArt. The extension requests descriptions for selected shared style IDs to build your prompt. Authorized administrators can submit style samples and details to OneClickArt for analysis by Google Gemini and sharing in the library. Loading a sample from a link contacts its image host.
- **Import from Midjourney.** Clicking the plus button retrieves that tile’s original image from Midjourney and uploads it to OneClickArt. This starts the Etsy listing workflow, including preparation of mockups and a draft for the connected shop. The app can use Google Gemini for listing content and send listing details and images to Etsy. Shop settings control any scheduled publishing.

## Storage, sharing and controls

OneClickArt stores designs in your workspace and uses Cloudflare R2 for file storage. By default, history items expire after 21 days. Print originals saved for listings are retained separately without automatic expiry so they remain available for fulfillment. Removing the extension clears its local storage. It does not remove downloads, workspace records, print files or Etsy listings.

Extension data is used to provide the artwork features described here. It is not sold, used for advertising or used for credit decisions. Only select images you have permission to use. You can turn off on-page buttons in the side panel, restrict site access in Chrome or remove the extension. For questions or requests about your account or stored artwork, contact your OneClickArt account administrator or the developer through the Chrome Web Store listing.
