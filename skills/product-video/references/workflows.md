# Monipix Product Video — Specialized Workflows

## 1. Storefront Hero Orbit (5s 16:9 / 1:1)

Use for Shopify, Amazon Brand Story, or product detail pages where clean geometry and label stability are top priorities.

1. Call `upload_product_video_image` with the source product image or HTTPS URL.
2. Quote `style: "studio"`, `motion: "orbit"`, `aspect_ratio: "16:9"` (or `"1:1"` for grid cards), `duration: 5`, `resolution: "720p"` (or `"1080p"` for final hero banners).
3. Wait for explicit confirmation before calling `create_product_video`.
4. Respect `pollAfterSeconds` (~8s) when calling `get_product_video_status` until `nextAction` is `present_output`.

## 2. Vertical 9:16 Social Product Ad (Reels / TikTok / Shorts)

Use for short paid social creatives or organic product showcases.

1. Quote `style: "social"` or `"lifestyle"`, `motion: "push_in"` or `"handheld"`, `aspect_ratio: "9:16"`, `duration: 5` or `10`.
2. Keep `additional_directions` focused on lighting, background props, and surface reflections. Avoid asking for rendered on-screen captions, prices, discount badges, or watermarks — add ad copy in the user's editor after export.

## 3. Luxury Hero Reveal

Use for fragrance, jewelry, watches, skincare, and premium hardware launches.

1. Quote `style: "luxury"`, `motion: "hero_reveal"`, `duration: 5` or `10`, `resolution: "1080p"`.
2. Use a single controlled camera reveal with soft specular highlights rather than complex multi-cut transitions.

## 4. Pre-Publish Fidelity & Retry Checklist

- Always remind the user to inspect product silhouette, packaging proportions, logos, labels, and readable text across all frames before publishing or running an ad.
- If the user asks to change duration, resolution, aspect ratio, style, or motion, request a new `quote_product_video` call before starting creation.
