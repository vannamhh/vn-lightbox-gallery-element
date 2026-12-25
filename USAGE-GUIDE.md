# Usage guide

This guide covers version 4.6.0. For installation and shortcode attributes, see the [README](README.md).

## Gallery fields

Galleries are stored in a post type named `gallery`, in a cloneable Meta Box group field with the ID `vn_gallery_items`. [example-metabox-config.php](example-metabox-config.php) contains the full field configuration.

The plugin reads these field IDs inside the group. Do not rename them.

| Field ID | Type | Description |
| --- | --- | --- |
| `item_type` | `select` | `image` or `video`. |
| `item_image` | `image_advanced` | Image for an `image` item. |
| `item_video_url` | `url` | YouTube or Vimeo link for a `video` item. |
| `item_thumbnail` | `image_advanced` | Optional thumbnail for a `video` item. |
| `item_title` | `text` | Optional. Used as the image's alternative text, and shown below the item when `show_title` is on. |
| `item_description` | `textarea` | Optional. Shown in the lightbox. |

The example configuration uses `visible` rules to show only the fields that match the item type. These rules need the [Meta Box Conditional Logic](https://docs.metabox.io/extensions/meta-box-conditional-logic/) extension.

## Video links

- YouTube: `watch`, `youtu.be`, `embed`, `shorts` and `live` links.
- Vimeo: `vimeo.com/123456789` and `vimeo.com/video/123456789` links.

## Options removed in 4.5.0

Versions before 4.5.0 could read a gallery from any page or post. These attributes no longer have any effect: `post_id`, `page_id`, `source_type`, `custom_post_type` and `custom_post_id`. Move the items to a `gallery` post and use `gallery_id`.

## Troubleshooting

**Nothing is shown.** Error messages are visible only to administrators, so view the page while logged in as one. Check that `gallery_id` belongs to a published `gallery` post, that Meta Box is active and that the gallery has items.

**An item is missing.** Items without a link or a thumbnail are skipped. When `WP_DEBUG` is on, the reason is written to the PHP error log.

**The gallery data looks wrong.** With `WP_DEBUG` on, open the gallery post as an administrator and add `?vn_gallery_debug=1` to its address to see the data the plugin reads.
