# Autopilot

A StreamNook plugin that earns Twitch drops and channel points in the background, without keeping a stream open. It runs as a separate program that StreamNook starts and talks to.

It does its own networking and uses your Twitch login, handed over by StreamNook's credential broker after you allow it, so it can watch and claim on your account.

## What it does

Enabling the plugin starts nothing on its own. It makes drops mining and optional background points farming available, and you choose what runs:

- Drops mining: click a drop in the Drops center and it mines that drop headlessly, no watching required. Stop or switch by clicking another. (Mine All auto-mines through your campaigns by the priority you set.)
- Background channel points farming is opt-in (off by default): turn it on in the plugin settings to farm points on your other followed channels. The channel you are actively watching is left to StreamNook itself, which already earns on it, so the plugin spends its slots on different channels.

It does all of its own networking and uses a Twitch login token that StreamNook's credential broker hands over only after you explicitly consent. Each watched minute is reported on both of Twitch's watch pipes: the `sendSpadeEvents` GraphQL mutation (drop progress) and the legacy spade endpoint (channel points), since Twitch credits the two separately.

## Settings

The settings page is the plugin's own (`ui/src/SettingsPage.tsx`), shown as the Settings tab of the Drops center while the plugin is enabled. It is built from StreamNook's shared settings components, and every change is saved to the app and passed to the engine. The Drops center's Mine and Stop controls drive the plugin through the `drops.run` / `drops.run-auto` / `drops.stop` hooks, and the plugin reports live progress back through the `drops.status` slot.

## Building

```
cargo build --release
```

The host runs `target/release/drops-farmer.exe`, as declared in `plugin.toml`.

## Developing against StreamNook

In StreamNook open the Marketplace, then Sources, and register this folder. Enabling it shows the capability consent once; the first time it needs your login token it asks again, specifically for that.
