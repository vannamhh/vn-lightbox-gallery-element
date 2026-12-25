# Changelog

## 4.6.0 - 2026-09-23

### Security

- Hide draft, private and password-protected galleries from visitors who cannot read them.
- Escape the output of `debug.php`, and load the file only when `WP_DEBUG` is on.
- Show error messages only to administrators.

### Fixed

- Translations were never loaded.
- Invalid markup and a duplicate ID in the lightbox arrows.
- Descriptions that were not read correctly in the lightbox.
- Invalid HTML in gallery items, and duplicate IDs when the same gallery appears twice on a page.
- YouTube `shorts`, `embed` and `live` links, and `watch` links with other parameters before the video ID.
- `example-metabox-config.php` now matches the fields the plugin reads.

### Changed

- Cache Vimeo thumbnail addresses instead of requesting them on every page view.
- Output images with `srcset` and `sizes`.
- Load the CSS and JavaScript in the page head when the page contains the shortcode.
- Remove duplicate and unused code.

## 4.5.0 - 2025-12-31

- Add column count and column spacing options for desktop, tablet and mobile.
- Read galleries only from the `gallery` post type, selected with `gallery_id`. This replaces the `post_id`, `page_id`, `source_type`, `custom_post_type` and `custom_post_id` attributes.

## 4.2.0 - 2025-12-23

- Add custom post types as a gallery source.

## 4.1.0 - 2025-11-19

- Fix how descriptions are shown in the lightbox, and change the arrow markup.

## 4.0.0 - 2025-11-18

- Initial release: UX Builder element, `[vn_gallery]` shortcode, images and videos in one gallery, and filter buttons.
