# Where the line goes, by platform

"The line" is the user's own copy of this one, with their site ID in both places:

```html
<script defer data-site="YOUR-SITE-ID" src="https://api.nevue.io/js/sites/YOUR-SITE-ID/tracker.js"></script>
```

Most of these platforms are changed in their own settings, not in a project folder. Give the user the steps and their line, ready to copy.

## WordPress

Guide: https://nevue.io/docs/install/wordpress. The user must be an administrator.

1. Open Plugins → Add New, search for WPCode, install it and activate it.
2. Open Code Snippets → Header & Footer.
3. Paste the line in the Header box and press Save Changes.
4. If there is a cache plugin, clear its cache. If a plugin merges or delays JavaScript, add `https://api.nevue.io` to its exclusions.

On WordPress.com, header code needs the Personal, Premium, Business or Commerce plan.

## Shopify

Guide: https://nevue.io/docs/install/shopify

1. Open Online Store. In the actions menu next to the theme, choose Duplicate. That is the backup.
2. In the same menu of the live theme, choose Edit code.
3. Open `theme.liquid` in the layout folder and paste the line just above `</head>`.
4. Press Save. A new theme needs the line again.

This measures the storefront: home, collections, products, blog and cart. It does not measure the checkout, and there is no Nevue app for Shopify. To count orders with their amount, the shop's own server sends them: see [events.md](events.md).

## Webflow

Guide: https://nevue.io/docs/install/webflow. Webflow allows custom code with an active Site plan or a paid Workspace.

1. Open Site settings → Custom code.
2. Paste the line in the Head code section and press Save changes.
3. Publish the site.

## Framer

Guide: https://nevue.io/docs/install/framer

1. Open Site Settings and find the custom code section.
2. Add an entry and paste the line. Placement: Start of `<head>`. Pages: All. Run: Once.
3. Publish the site. Framer does not run custom code in its preview.

## Wix

1. In the site's dashboard, open Settings → Custom Code.
2. Paste the line, choose All pages and place it in Head.
3. Apply.

Wix offers custom code to published sites with their own domain.

## Squarespace

1. Open the Code injection panel of the site.
2. Paste the line into Header and save.

Code injection depends on the Squarespace plan. Checkout pages do not support it.

## Google Tag Manager

Guide: https://nevue.io/docs/install/google-tag-manager. Use it only when Tag Manager is the only way in, because some blockers stop Tag Manager itself.

Do not use the ordinary line here. Tag Manager can drop its `data-site` attribute, and then nothing is counted.

1. Open Tags → New → Tag Configuration → Custom HTML and paste this:

   ```html
   <script>
   (function () {
     var s = document.createElement("script");
     s.setAttribute("data-site", "YOUR-SITE-ID");
     s.src = "https://api.nevue.io/js/sites/YOUR-SITE-ID/tracker.js";
     document.head.appendChild(s);
   })();
   </script>
   ```

2. Under Triggering, choose All Pages. Add no trigger for history changes: the script counts those by itself.
3. Press Preview and check that the tag fired. Then press Submit and publish the container.

## Vercel

Guide: https://nevue.io/docs/install/vercel. The line goes into the project, as for its framework. It is live with the next deployment.

Previews are not counted, because Nevue accepts only the address that was added. If the site is public at an address such as `my-app.vercel.app`, that exact address is the one to add in Nevue.

## Apps built with Lovable, Replit, Bolt or v0

Guide: https://nevue.io/for/ai-built-apps. If the app has an `index.html`, the line goes there, just above `</head>`. If it is a Next.js app, use the `Script` component in the root layout. Add in Nevue the published address, not the preview.

## Options in the HTML

The ordinary line takes its options from the account, under Settings → Tracking. To keep them in the code, use this line instead. It ignores the switches in the account:

```html
<script defer data-site="YOUR-SITE-ID" src="https://api.nevue.io/js/tracker.js"></script>
```

Never run both lines for the same site.

| Attribute | Effect |
| --- | --- |
| `data-outbound-links="true"` | Counts clicks on links to other sites |
| `data-file-downloads="true"` | Counts clicks on links to files |
| `data-forms="true"` | Counts forms sent. Field contents are never read |
| `data-contact-links="true"` | Counts clicks on email addresses and phone numbers, without the address or the number |
| `data-hash="true"` | Treats changes after the `#` as page changes. "Addresses with #/" must be on in the account too |
| `data-site-search="q"` | Records searches on the site from that query parameter |
| `data-exclude="/admin/*"` | Does not record these paths. Works with either line |

All options: https://nevue.io/docs/install#options

## Visitors with an ad blocker

The script and the visits can pass through the site's own domain. This needs a rule on the server or the hosting. Nevue shows the rule for Vercel, Next.js, Netlify, Cloudflare, nginx, Caddy and Apache: https://nevue.io/docs/own-address
