# VN Lightbox Gallery Element

A WordPress plugin that shows image and video galleries in a lightbox, for sites built with the [Flatsome](https://uxthemes.com/) theme and [Meta Box](https://metabox.io/).

## Features

- **VN Gallery** element in Flatsome's UX Builder, and a `[vn_gallery]` shortcode.
- Images, YouTube videos and Vimeo videos in the same gallery.
- Optional buttons that filter the gallery by all items, images or videos. The lightbox then moves only through the visible items.
- Column count for desktop, tablet and mobile, and five column spacing options.
- Optional title below each item. Item descriptions are shown in the lightbox.
- Uses the YouTube or Vimeo thumbnail when a video has no thumbnail of its own. Vimeo thumbnail addresses are cached for a week.
- Responsive image sizes (`srcset`) and lazy loading for uploaded images.
- Uses the Magnific Popup library that comes with Flatsome. No lightbox library is bundled.
- Loads its CSS and JavaScript only on pages that show a gallery.
- Hides draft, private and password-protected galleries from visitors who cannot read them.

## Requirements

- WordPress 5.8 or later
- PHP 7.4 or later
- Flatsome
- Meta Box, with support for `group` fields (the [Meta Box Group](https://docs.metabox.io/extensions/meta-box-group/) extension)
- A post type named `gallery`. The plugin does not register it.

## Installation

1. Download this repository and place it in `wp-content/plugins/vn-lightbox-gallery-element`.
2. Activate **VN Lightbox Gallery Element** from the Plugins screen.
3. Register a post type named `gallery`, in code or with a Meta Box extension.
4. Add the gallery fields to that post type. Copy [example-metabox-config.php](example-metabox-config.php) into your theme, or create the same fields yourself. The field IDs are listed in the [usage guide](USAGE-GUIDE.md).

## Usage

1. Create a gallery, add image and video items, and publish it.
2. In UX Builder, add the **VN Gallery** element from the **Content** category and select the gallery. The list shows up to 100 published galleries.

Or use the shortcode:

```
[vn_gallery gallery_id="123"]
[vn_gallery gallery_id="123" filters="false" show_title="true" columns="3" columns__sm="1"]
```

| Attribute | Default | Description |
| --- | --- | --- |
| `gallery_id` | | ID of the gallery post. Required. |
| `filters` | `true` | Show the filter buttons. |
| `show_title` | `false` | Show item titles below the thumbnails. |
| `columns` | `4` | Columns on desktop. The stylesheet supports 1 to 8. |
| `columns__md` | `columns`, up to 3 | Columns on tablet, below 850px. |
| `columns__sm` | `columns`, up to 2 | Columns on mobile, below 550px. |
| `col_spacing` | `normal` | `collapse`, `xsmall`, `small`, `normal` or `large`. |
| `class` | | Extra CSS classes, separated by spaces. |
| `field` | `vn_gallery_items` | ID of the Meta Box group field. |

The filter buttons, element labels and error messages are in Vietnamese. The plugin has no translation files yet.

See the [usage guide](USAGE-GUIDE.md) for the field list and troubleshooting.

### Known issues

**Columns.** If Flatsome's stylesheet loads after the plugin's, the gallery shows one item per row whatever the column settings are. This CSS, added to your child theme, restores the columns:

```css
.vn-gallery-grid.row { display: grid; }
```

**Lightbox arrows.** The previous and next buttons work, but their icon belongs to an icon font that is not included. Without that font, the buttons show an empty box. Set your own icon on `.mfp-gallery .mfp-arrow .fb-icon-arrow::before`.

## Changelog

### 4.6.0

- Hide draft, private and password-protected galleries from visitors who cannot read them.
- Cache Vimeo thumbnail addresses instead of requesting them on every page view.
- Add responsive image sizes.
- Recognize YouTube Shorts, embed and live links.
- Fix translation loading, the lightbox arrows and invalid HTML in gallery items.

See [CHANGELOG.md](CHANGELOG.md) for earlier versions.

## Author

Hoang Nam (https://github.com/vannamhh)

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).

The two icons in the UX Builder placeholder come from Google's [Material Icons](https://github.com/google/material-design-icons), licensed under Apache-2.0.
