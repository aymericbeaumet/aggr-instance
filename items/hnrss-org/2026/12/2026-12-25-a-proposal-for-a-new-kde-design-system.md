---
title: A proposal for a new KDE design system
link: https://thelibre.news/a-proposal-for-a-new-kde-styling-system/
source: hnrss-org
published: 2026-12-25T04:38:21Z
updated: 2026-12-25T04:38:21Z
first_seen: 2026-12-26T02:35:40.767901197Z
authors:
- luyu_wu
labels:
- desktops
- kde planet
content: extracted
html: 2026-12-25-a-proposal-for-a-new-kde-design-system.html
remote_preview:
  url: https://thelibre.news/content/images/2026/12/tokamak-design-mock-2-dark.webp
---

(Warning: I want to remind everyone that this is my personal proposal. The opinions here are mine, and this is not a KDE decision or KDE's plan.)

I've been designing a complete visual style for KDE Plasma and its applications, called Tokamak style. The full specification is up on the [Tokamak design page](https://nicco.love/tokamak/design/?ref=thelibre.news). Alongside it, I built a [gallery of mockups](https://nicco.love/plasma-mockups/?style=tokamak&ref=thelibre.news) showing 47 application windows and 29 Plasma screens in light and dark schemes.

![Dolphin and Konsole side by side, light](https://thelibre.news/content/images/size/w2400/2026/12/tokamak-design-mock-1.webp)

![Kickoff open on the desktop, light](https://thelibre.news/content/images/size/w2400/2026/12/tokamak-design-mock-2.webp)

![System Settings, light](https://thelibre.news/content/images/2026/12/tokamak-design-mock-3.webp)

![Dolphin and Konsole side by side, dark](https://thelibre.news/content/images/size/w2400/2026/12/tokamak-design-mock-1-dark.webp)

![Kickoff open on the desktop, dark](https://thelibre.news/content/images/size/w2400/2026/12/tokamak-design-mock-2-dark.webp)

![System Settings, dark](https://thelibre.news/content/images/2026/12/tokamak-design-mock-3-dark.webp)

The desktop with windows, Kickoff and System Settings

You can open a couple directly, like [the desktop with windows](https://nicco.love/plasma-mockups/mockups/plasma/desktop-windows.html?style=tokamak&ref=thelibre.news) or [Dolphin](https://nicco.love/plasma-mockups/mockups/apps/dolphin/icons.html?style=tokamak&ref=thelibre.news), or try the style in a real session with the [Tokamak ISO](https://nicco.love/tokamak/?ref=thelibre.news#desktop), a KDE Linux image.

By the way, if you want to support my hobby development, you can subscribe to the website here:

## Materials

Tokamak builds the interface out of four materials: Pastel, Frost, Glaze and Veil.

![Pastel, Frost, Glaze and Veil side by side, light above and dark below](https://thelibre.news/content/images/2026/12/tokamak-design-hero.webp)\
Pastel, Frost, Glaze and Veil side by side on the same piece of wallpaper

### Pastel

Pastel is a solid surface for persistent elements that aren't interacted with directly, like window content backgrounds and sidebars. Being fully opaque gives maximum contrast and readability, while a slight tint from the wallpaper's accent color keeps windows tied to the desktop without letting the wallpaper show through.

![Dolphin, Info Center, KWrite and Elisa, light](https://thelibre.news/content/images/2026/12/tokamak-design-pastel.webp)

![Dolphin, Info Center, KWrite and Elisa, dark](https://thelibre.news/content/images/2026/12/tokamak-design-pastel-dark.webp)

Dolphin, Info Center, KWrite and Elisa, each on a different wallpaper

Inside Pastel, wells group things together and hold input. A well sits one step deeper than the Pastel around it, with a hairline border and a soft inner shadow.

![Grouped cards, text fields, a slider and spin boxes, light](https://thelibre.news/content/images/2026/12/tokamak-design-wells.webp)

![Grouped cards, text fields, a slider and spin boxes, dark](https://thelibre.news/content/images/2026/12/tokamak-design-wells-dark.webp)

Grouped cards, fields, a slider and spin boxes

All individual controls are collected on the [components page](https://nicco.love/plasma-mockups/components.html?style=tokamak&ref=thelibre.news).

### Frost

Frost is for surfaces that come and go, have some interactive aspect and may cover other content: popups, menus, tooltips, dialogs, notifications and OSDs. It also makes the panel, window header areas and status bars.

![Okular, a notification, the volume OSD and the Volume popup, light](https://thelibre.news/content/images/2026/12/tokamak-design-frost.webp)

![Okular, a notification, the volume OSD and the Volume popup, dark](https://thelibre.news/content/images/2026/12/tokamak-design-frost-dark.webp)

Okular's title bar and tool bars, a notification over the panel, the volume OSD and the Volume popup

It's built from multiple layers: a strong blur of what's behind it, a boost to saturation, brightness and contrast so text stays readable over both dark and light backgrounds, and a 90% opaque tint on top.

### Glaze

Glaze is for elements you click or touch directly: buttons, list items, menu items, tabs and toggles. It's lit from the pointer and reacts as the pointer gets closer.

![Hovered buttons, menu items and places, and toggles, light](https://thelibre.news/content/images/2026/12/tokamak-design-glaze.webp)

![Hovered buttons, menu items and places, and toggles, dark](https://thelibre.news/content/images/2026/12/tokamak-design-glaze-dark.webp)

A hovered button, a hovered menu item, a hovered and a selected place in Dolphin, and toggles

It has distinct looks for hover, active and focus states, and uses different colors depending on whether a control can be toggled.

### Veil

Veil is a transparent surface that helps you focus on the active element by slightly blurring and desaturating what sits underneath. It wraps around the active window, tooltips, menus and KRunner.

![KRunner, a tooltip, a dialog and a menu with their surroundings blurred, light](https://thelibre.news/content/images/2026/12/tokamak-design-veil.webp)

![KRunner, a tooltip, a dialog and a menu with their surroundings blurred, dark](https://thelibre.news/content/images/2026/12/tokamak-design-veil-dark.webp)

KRunner over Konsole, a task tooltip, Kate's Close Document dialog and the desktop menu

When a dialog blocks input to its window, Veil covers the entire window behind it. Its effect is strongest close to the element it highlights and fades out with distance.

## Motion

Motion shows where elements come from, where they go and what changed. Anything that moves or changes size uses a spring, while changes that only affect color or opacity use a fade.

### Timing and springs

Fades transition an element's colors, border and shadow together.

0:00

/0:08

The buttons of a dialog under the pointer

![](https://thelibre.news/content/media/2026/12/tokamak-design-motion-hover_thumb.jpg)

Springs are critically damped, so they never overshoot or bounce. If the target changes midway, the spring continues from its current position and speed.

0:00

/0:05

Kickoff clicked again while it is still opening

![](https://thelibre.news/content/media/2026/12/tokamak-design-motion-turn_thumb.jpg)

A spring's duration depends on how far an element travels rather than what kind of element it is, and measures how long it takes to cover 99% of that distance.

### Arcs

When an element moves or grows along both axes, one axis moves faster than the other so its path forms a curve rather than a straight line. By default, the vertical axis leads and takes 60% of the duration. On the way back, the leading axis swaps so the element traces the same arc in reverse.

0:00

/0:05

Dolphin opened from the task manager and minimized

![](https://thelibre.news/content/media/2026/12/tokamak-design-motion-window_thumb.jpg)

The same rule applies when an element resizes in place. When a window maximizes, its top and bottom edges arrive before the sides, and when it restores, the sides lead along the same path.

0:00

/0:05

Dolphin maximized and restored

![](https://thelibre.news/content/media/2026/12/tokamak-design-motion-maximize_thumb.jpg)

If an element starts from the left or right edge of the screen, the horizontal axis leads instead.

### Origin

A surface opened from another element grows out of that element and closes back into it. It starts right next to its origin as a small copy as wide as the origin, becoming fully opaque halfway through. While its shape differs from its final proportions, half of the difference is made up by squeezing the content and half by cropping it on the side away from the origin. Elements with no origin fade in place instead.

0:00

/0:06

The volume popup and the calendar opened from the panel

![](https://thelibre.news/content/media/2026/12/tokamak-design-motion-popup_thumb.jpg)

When a surface opens at the pointer, it grows out of the clicked point.

0:00

/0:05

The desktop menu opened at the pointer

![](https://thelibre.news/content/media/2026/12/tokamak-design-motion-menu_thumb.jpg)

A surface that describes another element, such as a tooltip, grows out of the element it describes.

### Direction

When one view replaces another, the content moves in the direction of navigation: going deeper brings the new view in from the right, and going back brings it in from the left. Both views move by 72 pixels; the old view fades out during the first two thirds of the transition, and the new view fades in during the last two thirds.

0:00

/0:06

Opening a folder in Dolphin and going back

![](https://thelibre.news/content/media/2026/12/tokamak-design-motion-folder_thumb.jpg)

Elements that appear on both pages stay still, while surrounding titles and buttons that change, such as the header of a multi-page popup, only fade.

### Making room

When an item changes position in a list or grid, it travels above the other items on a Pastel surface with a hairline border and a soft shadow while the others shift to make room.

0:00

/0:07

An application dragged to another place in Kickoff

![](https://thelibre.news/content/media/2026/12/tokamak-design-motion-reorder_thumb.jpg)

When an item leaves a list, like a network going out of range, it fades out and shrinks to 94%, and the remaining items close the gap 90 milliseconds later.

0:00

/0:06

Connecting to another network, then one going out of range

![](https://thelibre.news/content/media/2026/12/tokamak-design-motion-list_thumb.jpg)

### Gestures

During a gesture, the content follows the fingers directly. When the fingers lift, a spring continues at their speed: it completes the transition if it's past 25% of the way, and goes back otherwise.

0:00

/0:06

Four fingers opening the Overview

![](https://thelibre.news/content/media/2026/12/tokamak-design-motion-overview_thumb.jpg)

A quick flick, such as switching to the next desktop, still completes the transition from any distance if the fingers were moving fast enough to cover the whole way in one second.

## Iconography

Symbolic icons are for actions, states and files at any size; colorful icons are for applications, folders, the trash and the desktop from 32 pixels up. The pixel size tables are on the [design page](https://nicco.love/tokamak/design/?ref=thelibre.news#iconography).

### Symbolic icons

These are based on [Nuno Pinheiro's Oxygen symbolic icons](https://invent.kde.org/frameworks/oxygen-icons/-/tree/master/simbolicActions?ref=thelibre.news). Lines are 1 pixel wide at every size, aligned to the pixel grid with round ends, and circles are 1 pixel bigger than the drawing size. The object itself uses the text color filled at 10%, the action uses the accent color, and states or destructive actions use positive, neutral or negative colors filled at 25%. An icon can carry one badge in the bottom right corner, and the object's lines stop 1 pixel before it.

![The save icon at 16, 22 and 32 pixels on its pixel grid, light](https://thelibre.news/content/images/2026/12/tokamak-design-symbolic-size.webp)

![Icons in the text, accent, positive, neutral and negative colors, light](https://thelibre.news/content/images/2026/12/tokamak-design-symbolic-color.webp)

![New Folder on its pixel grid, Download, Save As and Properties, light](https://thelibre.news/content/images/2026/12/tokamak-design-symbolic-badge.webp)

![The save icon at 16, 22 and 32 pixels on its pixel grid, dark](https://thelibre.news/content/images/2026/12/tokamak-design-symbolic-size-dark.webp)

![Icons in the text, accent, positive, neutral and negative colors, dark](https://thelibre.news/content/images/2026/12/tokamak-design-symbolic-color-dark.webp)

![New Folder on its pixel grid, Download, Save As and Properties, dark](https://thelibre.news/content/images/2026/12/tokamak-design-symbolic-badge-dark.webp)

Sizes on the pixel grid, colors and badges

For "off" states, a 1 pixel line runs from the bottom left to the top right corner of the drawing with a 1 pixel gap on both sides. For level indicators like signal strength or volume, the missing part is drawn at 40% opacity.

### Colorful icons

Colorful icons build on [Ken Vermette's places icons](https://invent.kde.org/frameworks/breeze-icons/-/merge_requests/297?ref=thelibre.news) and Breeze application icons like KDevelop, Konqueror and KolourPaint. Each icon is drawn in four steps: a flat shape of at most three layers, light coming from above, 1 pixel highlight and shadow edges at the top and bottom, and a symbol on top.

Applications keep their own colors and materials across light and dark schemes, using the accent color only on small parts, and each needs its own silhouette or main color. Folders take the wallpaper's accent color, slightly darkened.

![The Konsole icon and a folder drawn in four steps, light](https://thelibre.news/content/images/2026/12/tokamak-design-colorful-steps.webp)

![KDevelop, Konqueror, KolourPaint, Elisa, System Settings and Ark, light](https://thelibre.news/content/images/2026/12/tokamak-design-colorful-apps.webp)

![Folders on four wallpapers, each in the accent color of its wallpaper, light](https://thelibre.news/content/images/2026/12/tokamak-design-colorful-folders.webp)

![The Konsole icon and a folder drawn in four steps, dark](https://thelibre.news/content/images/2026/12/tokamak-design-colorful-steps-dark.webp)

![KDevelop, Konqueror, KolourPaint, Elisa, System Settings and Ark, dark](https://thelibre.news/content/images/2026/12/tokamak-design-colorful-apps-dark.webp)

![Folders on four wallpapers, each in the accent color of its wallpaper, dark](https://thelibre.news/content/images/2026/12/tokamak-design-colorful-folders-dark.webp)

The four drawing steps, applications and folders in the wallpaper's accent color

The trash uses the text color, so it adapts between light and dark schemes, with a metal base.

## Implementation

Everything works today in my own branches of KDE's projects, Tokamak. Try out the ISO! Tokamak style itself is only CSS files, a few SVG icons, color schemes and an icon theme.

### Union

[Union](https://invent.kde.org/plasma/union?ref=thelibre.news) reads a style written in CSS (the stylesheet language used on the web) and draws Qt Widgets and Qt Quick applications with it. Before, it only allowed one shadow and one flat color per element. I rewrote how boxes are drawn so `box-shadow` takes a list of outside or `inset` shadows and `background` takes linear and radial gradients. This is what wells (inset shadow) and raised surfaces are made of.

```css
box-shadow: inset 0 1px 2px #00000030,
            0 14px 36px var(--drop);
```

Also a gradient can now be centered on the mouse with `at pointer` and used as a `border-image` along a button's edge. A new `border-image-proximity` property sets from how far away the edge starts to light up. The buttons next to the one under the pointer light up a little too. There is no special effect in the code for Tokamak; it's an ordinary gradient any style can use.

```css
button {
    border-image: radial-gradient(
        88px circle at pointer, #0003, #0001);
    border-image-proximity: 60px 55%;
}
```

Before, colors jumped in Union when a button was hovered or pressed. I added support for the CSS `transition` property so colors, borders, shadows, opacity and scale animate instead.

```css
button {
    transition: background 120ms linear,
                scale 140ms ease-out;
}
```

### KWin

Before, KWin had one blur strength for the whole desktop, and rounded corners had jagged edges. With `org_kde_plasma_surface_effects_v1`, each window can have its own blur, saturation, contrast and brightness for Frost, with smooth corners. Windows that ask for nothing keep the setting in System Settings. In CSS this is `backdrop-filter`, as on the web.

I also added a new KWin effect called `focusveil` that blurs what is around the active window or an open menu: 2 pixels of blur right next to it, less and less up to 200 pixels away. The button that opened the menu stays sharp. If no window asks for it, the effect does nothing. In CSS it is the `::backdrop` of a window.

```css
menu::backdrop {
    inset: -200px;
    backdrop-filter: blur(2px) saturate(88%);
}
```

### Qt

Qt Quick draws menus inside the application's window, where KWin can't blur what is behind them. Qt can also open them as separate windows, but on Wayland menus opened in the wrong place and combo boxes closed at once. I patched Qt to fix that and to let a style ask for windows that can be transparent.

### Apps

Dolphin's files, the Places panel, Konsole's terminal and Kate's side bars are drawn by the applications themselves, so no style could reach them. I updated them to ask the style for spacing, highlights and text colors.

## Status

Nothing from the Tokamak branches has been submitted to KDE yet, and not every application matches its mockup yet.

I'm not sure I'll submit this to KDE! Depends on whether y'all like this :-) send me messages with your take.
