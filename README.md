# gtm-agent-signals

English | [日本語](README.ja.md)

A Google Tag Manager (web container) setup that sends browser environment values and mouse movement data to GA4, so you can study AI agent traffic.

## Why

More and more AI agents are visiting websites.
If you want to measure how people behave, that traffic is noise.
Yet GA4 currently gives you few clues for telling people and agents apart.

This setup is a set of building blocks that adds more of those clues.
I collected whatever the browser can provide, deliberately more than you probably need.
You don't have to use all of it.

It's fine if you just come away thinking, "I didn't know you could collect that."
And when you think, "An agent would probably behave like this, so I want to look into it," pick the parts you need and put them to use.

It only collects and sends data. It does not decide whether a visitor is an agent.

## What's included

| File | Description |
|---|---|
| `gtm-agent-signals.json` | Container file to import into GTM (variables, trigger, and tags) |

## Setup

### 1. Import the container

1. In GTM, go to **Admin** > **Import Container** and choose `gtm-agent-signals.json`
2. For the workspace, select **New**
3. Select **Merge**, then **Rename conflicting tags, triggers, and variables** (if you select **Overwrite**, the current contents of your container will be replaced)
4. Check the items to be added, then click **Confirm**

### 2. Set your measurement ID

Change the value of the `GA4 Measurement ID` variable from `G-XXXXXXXXXX` to your own GA4 measurement ID.

### 3. Keep a single Google tag

If you already have a Google tag with the same measurement ID, delete the imported Google tag and add the parameters listed under "Environment values" below to **Shared event settings** in your existing Google tag.
Do not run two Google tags with the same measurement ID.

### 4. Check and publish

1. Open a page in Preview and check that `page_view` has parameters starting with `env_`
2. Move the mouse, then switch to another tab or leave the page, and check that `mouse_signals` is sent (on devices without a mouse, it is sent when the page opens, with `mm_sample_count` set to 0)
3. Publish

### 5. Look at the data

- **BigQuery**: if you have set up the export, the values appear in `event_params` as they are
- **GA4 Explorations**: register the parameters you want as event-scoped custom dimensions (or custom metrics for numbers) to use them

#### A quick way to use it: ask Ask Advisor

Once the parameters are registered as custom definitions, you can also use them in Ask Advisor, the AI assistant inside GA4.
For example, you can ask:

> How much of my traffic is from agents?

Ask Advisor is in beta, so it may not appear depending on your account or language settings.

### 6. Update your privacy policy

This setup sends browser environment information and mouse activity to Google. State what you collect, where it is sent, and why in your site's privacy policy or equivalent.

## Data sent

### Environment values (added to every event)

`env_webdriver` `env_webgl_renderer` `env_webgl_vendor` `env_hardware_concurrency` `env_device_memory` `env_max_touch_points` `env_screen_wh` `env_pixel_ratio` `env_timezone` `env_languages_count` `env_platform` `env_cookie_enabled` `ua_raw` `ua_vendor` `ua_language` `touch_support`

### Mouse movement (`mouse_signals` event)

`mm_sample_count` `mm_mean_speed` `mm_max_speed` `mm_speed_cv` `mm_straightness` `mm_direction_changes` `mm_accel_sign_flips` `mm_had_move_before_click`

These are calculated from up to the last 50 recorded points. `mm_straightness` is the distance traveled divided by the distance between the start and end points, so the closer it is to 1, the straighter the path.

### Limits

- `mouse_signals` carries 24 parameters: 16 environment values and 8 mouse values. The GA4 limit is 25, so if you add two or more parameters, some will not be recorded
- Each value can be up to 100 characters. `ua_raw` and `env_webgl_renderer` may be cut off

## License

[MIT](LICENSE)
