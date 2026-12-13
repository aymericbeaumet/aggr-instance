---
title: Installing PWA just became way easier
link: https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/
source: hnrss-org
published: 2026-12-13T00:21:40Z
updated: 2026-12-13T00:21:40Z
first_seen: 2026-12-13T14:58:13.990724944Z
authors:
- sandromaglione
content: extracted
html: 2026-12-13-installing-pwa-just-became-way-easier.html
remote_preview:
  url: https://winblogs.thesourcemediaassets.com/sites/33/2020/09/Edge-Hero-scaled.jpg
---

The web is a great platform for building, discovering, and using applications. That’s why we’ve been working with the Chromium open-source community to make web app installation simpler and more flexible.

We’re excited to announce a new feature, available in Microsoft Edge and other Chromium-based browsers today, making it easier for you all to install the web apps you love and giving web developers new ways to reach users: the **Web Install API**.

## The web is already full of great apps

Chances are that you already use a lot of different apps in your browser for work, creativity, communication, or entertainment all the time. You might not realize that some of them can also be installed on your device to use them like any other standalone application.

Today, however, installing a web app isn’t always obvious. Maybe there’s an installation icon in the browser, or maybe the website offers instructions. Often, however, you might not realize that installing the app is even possible at all. Developers have also had limited control over when and how installation of their own app is offered to you.

## Installing web apps should be simple

With the Web Install API, the web apps you already use in Microsoft Edge can now present an installation button directly in their own user interfaces, when and where they see fit. When you click that button, the browser takes over, offering a familiar and trusted installation experience:

[![Microsoft Edge installation dialog for the PWAmp music player](https://winblogs.thesourcemediaassets.com/sites/33/2026/12/web-install-pwamp-install-dialog.png)](https://winblogs.thesourcemediaassets.com/sites/33/2026/12/web-install-pwamp-install-dialog.png)

Try it yourself: [PWAmp, our demo music player](https://microsoftedge.github.io/Demos/pwamp/?about), has an install button built right into its interface.

The new installation button makes installing web apps more discoverable and more intuitive.

This doesn’t mean any website can silently install apps on your machine. Microsoft Edge remains in control of the installation flow, and your intent as a user remains central to the experience.

## Bringing app store experiences to the open web

The Web Install API isn’t limited to web apps installing themselves. It can also be used by store websites to trigger the installation of other web apps.

In fact, the ability to trigger the installation flow from another site is a key part of the Web Install API, and it gives you a way to both discover and install web apps at the same time. You find a great web app through a curated catalog or a recommendation, and you can then install that web app on your device, right from where you are:

[![Contoso app store showing web apps and an installation dialog](https://winblogs.thesourcemediaassets.com/sites/33/2026/12/web-install-contoso-app-store.png)](https://winblogs.thesourcemediaassets.com/sites/33/2026/12/web-install-contoso-app-store.png)

Try it yourself: browse [the Contoso App store demo](https://microsoftedge.github.io/Demos/pwa-store/) and install any of the apps in its catalog, without leaving the page.

When a web app is installed through the Web Install API, it gets its own icon in the Start menu and taskbar and its own separate window, so it looks and feels like a separate app on your device. However, Microsoft Edge still runs this app behind the scenes, providing you with the privacy and security benefits that underpin the web platform, and respecting any policies your organization has in place.

## Guidance for web developers

If you’re a web developer and are excited to start using the Web Install API on your own website, there are two options available to you:

- The HTML \<install> element, a browser-provided install button you can just drop in.
- The navigator.install() browser API, giving you more control over the installation experience.

The HTML \<install> element gives you a simple declarative way to get started while providing users with a browser-managed button they can quickly recognize. To install your own app, just drop the element in your HTML page:

```
<install></install>
```

And to install a cross-origin app, just point to its manifest. You can even add fallback content that links to the app instead if the browser doesn’t support the install element yet:

```
<install manifest="https://awesome-app.com/manifest.webmanifest">
  <a href="https://awesome-app.com/">Launch Awesome App</a>
</install>
```

It’s a great option that requires very few code changes to your existing app and gives your users a highly trusted way to install either your own app or third-party apps.

The browser is responsible for the general appearance of the button and its content, but you can still customize the button to match your app’s look and feel if you want:

[![Two examples of customized Install buttons](https://winblogs.thesourcemediaassets.com/sites/33/2026/12/web-install-button-styles.png)](https://winblogs.thesourcemediaassets.com/sites/33/2026/12/web-install-button-styles.png)

To learn more, check out our [usage instructions and demo](https://github.com/MicrosoftEdge/Demos/blob/main/pwa-install-element/README.md) and [MDN for the full documentation](https://developer.mozilla.org/docs/Web/HTML/Reference/Elements/install).

If you need more control, for example by creating your own installation UI using HTML and CSS, use the navigator.install() browser API. This API lets you write your own HTML, CSS, and JavaScript code to design the installation experience, giving you full control over the UI. It’s more work, but it’s also a lot more flexible and can therefore adapt to more use cases.

However, because you design the installation experience yourself, installing apps via the navigator.install() API is subject to user permission, while the \<install> button isn’t.

To install your own app:

```
const button = document.querySelector('#install');
button.addEventListener('click', async () => {
  try {
    await navigator.install();
  } catch (error) {
    if (error.name === 'DataError') {
      // Invalid install data.
    } else if (error.name === 'AbortError') {
      // The user cancelled, or the browser rejected the installation.
    }
  }
});
```

To install a third-party app instead, pass the app manifest URL and, optionally, its manifest ID, to the install method:

```
await navigator.install({
  manifest: 'https://awesome-app.com/manifest.webmanifest',
  manifestId: 'https://awesome-app.com/?source=pwa'
});
```

To learn more, see our [usage instructions and demo](https://github.com/MicrosoftEdge/Demos/blob/main/pwa-install-api/README.md), and [MDN for the full documentation](https://developer.mozilla.org/docs/Web/API/Navigator/install).

Oh, and if you’re using [GitHub Copilot CLI](https://github.com/github/copilot-cli) or another AI-powered coding assistant, you can also get all the support you need to use the Web Install API by installing [Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance), a set of AI coding skills we’re developing in collaboration with Google that includes guidance for web app installation.

The Microsoft Edge team has collaborated with the Chrome team to implement the API in Chromium. It is now available by default in Edge and Chrome version 158 and later (or other Chromium-based browsers with matching versions), on Windows, macOS, Linux, and ChromeOS.

If you manage Microsoft Edge in your organization, your existing web app policies still apply. For example, the [WebAppInstallByUserEnabled](https://learn.microsoft.com/deployedge/microsoft-edge-policies/webappinstallbyuserenabled) policy lets you turn off user-initiated web app installation entirely.

## Discover and install your favorite apps

The web makes it very easy to discover and to share content. And now, with the Web Install API in Microsoft Edge and other Chromium-based browsers, we’re making it easier to install apps too.

So, be on the lookout for new install experiences on your favorite web apps and, if you’re a web developer, try the Web Install API and let us know what you think.
