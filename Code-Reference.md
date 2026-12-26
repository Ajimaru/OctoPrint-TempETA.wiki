# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`a6013e6`](https://github.com/Ajimaru/OctoPrint-TempETA/commit/a6013e69abe6bdf31309e104f7264dc6b837eb35)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_temp_eta`](#octoprint_temp_eta) · [`octoprint_temp_eta.calculator`](#octoprint_temp_etacalculator) · [`octoprint_temp_eta.mqtt_publisher`](#octoprint_temp_etamqtt_publisher) · [`octoprint_temp_eta.mqttcore`](#octoprint_temp_etamqttcore)

**JavaScript:** [`octoprint_temp_eta/static/js/settings_help.js`](#octoprint_temp_etastaticjssettings_helpjs) · [`octoprint_temp_eta/static/js/temp_eta-mqtt.js`](#octoprint_temp_etastaticjstemp_eta-mqttjs) · [`octoprint_temp_eta/static/js/temp_eta.docs.js`](#octoprint_temp_etastaticjstemp_etadocsjs) · [`octoprint_temp_eta/static/js/temp_eta.js`](#octoprint_temp_etastaticjstemp_etajs)

## Python

### `octoprint_temp_eta`

OctoPrint Temperature ETA plugin implementation.

Contains the main plugin class, fallback stubs for type checking environments,
and runtime hooks used by OctoPrint.

#### class `LoggerLike`

Bases: `Protocol`

Logging interface required by the plugin.

<details>
<summary>Methods (4)</summary>

**`debug(msg: str, *args: Any, **kwargs: Any) -> None`**

Log a debug message.

**`info(msg: str, *args: Any, **kwargs: Any) -> None`**

Log an info message.

**`error(msg: str, *args: Any, **kwargs: Any) -> None`**

Log an error message.

**`warning(msg: str, *args: Any, **kwargs: Any) -> None`**

Log a warning message.

</details>

#### class `SettingsLike`

Bases: `Protocol`

Settings interface required by the plugin.

<details>
<summary>Methods (7)</summary>

**`get_boolean(path: Sequence[str]) -> bool`**

Return the setting at ``path`` as a boolean.

**`get_float(path: Sequence[str]) -> float`**

Return the setting at ``path`` as a float.

**`get_int(path: Sequence[str]) -> int`**

Return the setting at ``path`` as an integer.

**`get(path: Sequence[str]) -> Any`**

Return the setting at ``path``.

**`global_get(path: Sequence[str]) -> Any`**

Return the global OctoPrint setting at ``path``.

**`set(path: Sequence[str], value: Any) -> None`**

Set the setting at ``path`` to ``value``.

**`save() -> None`**

Persist the settings.

</details>

#### class `PluginManagerLike`

Bases: `Protocol`

Plugin manager interface required by the plugin.

<details>
<summary>Methods (1)</summary>

**`send_plugin_message(identifier: str, payload: dict[str, Any]) -> None`**

Send a plugin message with ``payload`` to the frontend.

</details>

#### class `PrinterProfileManagerLike`

Bases: `Protocol`

Printer profile manager interface required by the plugin.

<details>
<summary>Methods (1)</summary>

**`get_current_or_default() -> dict[str, Any]`**

Return the current printer profile, or the default one.

</details>

#### class `PrinterLike`

Bases: `Protocol`

Printer interface required by the plugin.

<details>
<summary>Methods (4)</summary>

**`register_callback(callback: Any) -> None`**

Register a printer callback.

**`is_printing() -> bool`**

Return whether the printer is printing.

**`is_paused() -> bool`**

Return whether the print is paused.

**`get_state_id() -> str`**

Return the printer's state identifier.

</details>

#### class `TempETAPlugin`

Bases: `PrinterCallbackBase`, `StartupPluginBase`, `ShutdownPluginBase`, `TemplatePluginBase`, `SettingsPluginBase`, `AssetPluginBase`, `EventHandlerPluginBase`, `SimpleApiPluginBase`

Main plugin implementation for Temperature ETA.

Implements OctoPrint Issue #469: Show estimated time remaining
for printer heating (bed, hotend, chamber).

<details>
<summary>Methods (24)</summary>

**`__init__()`**

Initialize plugin with temperature history tracking.

**`on_after_startup()`**

Called after OctoPrint startup, register for temperature updates.

**`initialize() -> None`**

Set up MQTT publishing via the OctoPrint-MQTT plugin helper.

Subscribed here: OctoPrint-MQTT connects later and subscribes then.

**`on_shutdown() -> None`**

Mark the instance offline on the broker.

**`get_sorting_key(context: str | None=None) -> int | None`**

Shut down before OctoPrint-MQTT disconnects, so offline still goes out.

**`on_printer_add_temperature(data)`**

Called when new temperature data is available (~2Hz).

**Parameters**

- `data` (dict): Temperature data from OctoPrint { "bed": {"actual": float, "target": float}, "tool0": {"actual": float, "target": float}, ... }

**`on_printer_send_current_data(_data)`**

Stub: Called when current printer data is sent (required by callback
interface).

**`on_printer_add_log(_data)`**

Stub: Called when log entry is added (required by callback interface).

**`on_printer_add_message(_data)`**

Stub: Called when printer message is added (required by callback interface).

**`on_event(event, _payload)`**

Handle OctoPrint events to keep UI state consistent.

Clears all ETAs immediately on disconnect or printer errors so the navbar/tab
do not keep showing stale countdowns.

**Parameters**

- `event` (str): OctoPrint event name
- `payload` (dict): Event payload

**`get_settings_defaults()`**

Return the default settings for the plugin.

**Returns:** dict: Dictionary containing default plugin settings.

**`get_settings_version() -> int`**

Return the settings format version for migration handling.

**`on_settings_migrate(target: int, current: int | None) -> None`**

Migrate stored plugin settings to the current format.

Version 2 delegates the MQTT broker connection to the OctoPrint-MQTT
plugin; the plugin's own broker settings (including the stored
password) are removed from config.yaml.

**`get_template_vars() -> dict[str, Any]`**

Expose the plugin version to the settings header.

**Returns:** Template variables; OctoPrint prefixes them with ``plugin_&lt;id&gt;_``.

**`is_template_autoescaped() -> bool`**

Enable autoescaping for all plugin templates.

Opt-in to OctoPrint's template autoescaping (OctoPrint 1.11+) to reduce
XSS risk from unescaped injected variables.

**Returns:** bool: True to enable autoescaping.

**`get_template_configs()`**

Configure which templates to use and how to bind them.

**Returns:** list: List of template configuration dictionaries.

**`on_settings_save(data: dict[str, Any]) -> dict[str, Any]`**

Persist settings and clear UI/state when disabling the plugin.

OctoPrint applies settings changes only on save. When the plugin is disabled,
we actively clear any previously shown countdowns in navbar/tab so the UI
does not keep showing stale values.

**Parameters**

- `data` (dict): Settings data posted from the UI.

**`get_assets()`**

Return static assets (JS, CSS, LESS) to be included.

**Returns:** dict: Dictionary with asset types and their file paths.

**`is_api_protected() -> bool`**

Whether the Simple API requires an authenticated user.

OctoPrint's default for this will switch from False to True in the
future. We explicitly opt in to avoid relying on defaults.

**`is_api_adminonly() -> bool`**

Whether the Simple API is restricted to admin users.

**`get_api_commands() -> dict[str, list]`**

Return supported Simple API commands for the plugin.

**`on_api_get(_request: Any)`**

Return plugin status for the Simple API GET endpoint.

Exposes whether the OctoPrint-MQTT plugin (the delegation target for
all MQTT publishing) is available and whether MQTT publishing is
enabled, so the settings UI can warn when the MQTT plugin is missing.
The broker connection itself is owned by the OctoPrint-MQTT plugin.

**`on_api_command(command: str, _data: dict[str, Any])`**

Handle Simple API commands.

**`get_update_information()`**

Provide update information for the Software Update plugin.

**Returns:** dict: Update configuration for the plugin.

</details>

### `octoprint_temp_eta.calculator`

Temperature ETA calculation algorithms.

This module provides pure calculation logic for estimating time remaining
until a printer heater reaches its target temperature or cools down.

All functions are stateless and independent of OctoPrint plugin mechanics,
making them easy to test and maintain.

#### Functions

<details>
<summary>Functions (4)</summary>

**`calculate_linear_eta(history: deque, target: float, window_seconds: float=10.0) -> float | None`**

Calculate ETA assuming constant heating rate.

Estimates the heating rate by least-squares regression over all samples
within the recent time window and extrapolates linearly to the target.

**Parameters**

- `history`: Deque of (timestamp, actual_temp, target_temp) tuples
- `target`: Target temperature in degrees
- `window_seconds`: Time window for rate calculation (default: 10s)

**Returns:** Estimated seconds to target, or None if insufficient data or the heater is not heating within the window

**`calculate_exponential_eta(history: deque, target: float, window_seconds: float=30.0) -> float | None`**

Calculate ETA accounting for thermal asymptotic behavior.

Uses exponential model: T(t) = T_final - (T_final - T_0) * e^(-t/tau)
Falls back to linear estimation when insufficient data or poor fit.

**Parameters**

- `history`: Deque of (timestamp, actual_temp, target_temp) tuples
- `target`: Target temperature in degrees
- `window_seconds`: Time window for exponential fit (default: 30s)

**Returns:** Estimated seconds to target, or None if insufficient data

**`calculate_cooldown_linear_eta(cooldown_history: deque, goal_c: float, window_seconds: float=60.0) -> float | None`**

Linear cooldown ETA from recent slope.

Estimates the cooling rate by least-squares regression over all samples
within the recent time window and extrapolates linearly to the goal. The
result is capped at 24 hours.

**Parameters**

- `cooldown_history`: Deque of (timestamp, temp) tuples
- `goal_c`: Target cooldown temperature in degrees
- `window_seconds`: Time window for fit (default: 60s)

**Returns:** Estimated seconds to goal, or None if insufficient data or the heater is not cooling within the window

**`calculate_cooldown_exponential_eta(cooldown_history: deque, ambient_c: float, goal_c: float, window_seconds: float=60.0) -> float | None`**

Exponential cooldown ETA (Newton's law of cooling).

Models cooldown as: T(t) = T_ambient + (T_0 - T_ambient) * e^(-t/tau)

</details>

### `octoprint_temp_eta.mqtt_publisher`

MQTT publisher for Temperature ETA plugin.

Publishes through the OctoPrint-MQTT plugin; broker host, credentials and TLS
are configured there. The shared core (mqttcore.py) adds a retained
online/offline status topic, keeps the Home Assistant discovery configs in step
with the broker and publishes everything again after Home Assistant or the
broker restarts. Integration is read-only: the plugin subscribes only to those
announcements and cannot be controlled via MQTT.

#### class `MqttPublisher`

Thread-safe MQTT publisher on top of the shared MQTT core.

Keeps the payload format of ``{topic}/{heater}/eta`` and
``{topic}/{heater}/state_change``, including per-heater publish
throttling and state transition events.

<details>
<summary>Methods (11)</summary>

**`__init__(logger: Any, plugin_version: str='', clock: Callable[[], float]=time.monotonic, **core_options: Any)`**

Initialize the publisher.

**Parameters**

- `logger`: Logger instance for debug/info messages
- `plugin_version`: Plugin version, used in discovery device info
- `clock`: Monotonic clock, replaceable in tests
- `core_options`: Extra arguments for the shared core (tests)

**`initialize(plugin_manager: Any, lwt: str | None=None, heaters: Callable[[], list[str]] | None=None) -> None`**

Take the OctoPrint-MQTT helpers and subscribe.

Call from the plugin's ``initialize()``: OctoPrint-MQTT connects later
and subscribes then.

**Parameters**

- `plugin_manager`: OctoPrint plugin manager instance
- `lwt`: OctoPrint-MQTT's last-will topic, see mqttcore.lwtTopic()
- `heaters`: Returns the heater names to announce to Home Assistant

**`start_timer() -> None`**

Run tick() once a second on a daemon thread.

**`shutdown() -> None`**

Mark the instance offline and stop the timer.

**`is_mqtt_plugin_available() -> bool`**

Check whether the OctoPrint-MQTT publish helper was acquired.

**Returns:** bool: True if the OctoPrint-MQTT plugin is installed and enabled

**`is_operational() -> bool`**

Check whether publishing is enabled and the helper is available.

**`status_info() -> dict[str, Any]`**

What the settings dialog shows about the connection.

**`configure(settings: dict[str, Any]) -> None`**

Update MQTT configuration from plugin settings.

**Parameters**

- `settings`: Dictionary with MQTT configuration keys

**`desired_configs(identity: Identity) -> dict[str, str]`**

Config topic to JSON payload per entity; empty while discovery is off.

**`tick() -> None`**

Keep the broker in step; after a reconnect send the last ETAs again.

**`publish_eta_update(heater: str, eta: float | None, eta_kind: str | None, target: float | None, actual: float | None, cooldown_target: float | None=None) -> None`**

Publish ETA update for a heater.

**Parameters**

- `heater`: Heater name (bed, tool0, chamber)
- `eta`: ETA in seconds, or None
- `eta_kind`: "heating", "cooling", or None
- `target`: Target temperature
- `actual`: Actual temperature
- `cooldown_target`: Cooldown target temperature (if applicable)

</details>

### `octoprint_temp_eta.mqttcore`

Shared MQTT plumbing on top of the OctoPrint-MQTT plugin.

Per-instance topics, a retained online/offline status topic, Home Assistant
discovery configs kept in step with the broker, and a full republish after Home
Assistant or the broker restarts. Keep this file identical in
SpoolManagerExtended, TempETA and MaintenanceManagerProPlus.

#### class `Identity`

Where an instance publishes; equal identities use the same topics.

<details>
<summary>Methods (8)</summary>

_property_ **`topic()`**

The state topic; the other topics of the instance sit below it.

_property_ **`statusTopic()`**

Availability topic of this instance (``&lt;topic&gt;/status``).

_property_ **`deviceId()`**

Home Assistant device id built from node and slug.

_property_ **`birthTopic()`**

Home Assistant birth/status topic (``&lt;prefix&gt;/status``).

_property_ **`configWildcard()`**

Subscription pattern matching all discovery configs of this device.

**`configTopic(component, objectId)`**

Return the discovery config topic for a component and object id.

**`isConfigTopic(topic)`**

Return whether ``topic`` is a discovery config topic of this device.

**`device(product, model, version)`**

The Home Assistant device block of this instance.

</details>

#### class `MqttCore`

Publishing, status and discovery for one plugin instance.

The OctoPrint-MQTT callbacks only queue what arrived; tick() does the work on
the caller's timer thread. Every publish goes out without OctoPrint-MQTT's
queue, whose flush ignores the retained flag of each message.

<details>
<summary>Methods (9)</summary>

**`start(pluginManager, identity, enabled, qos=0, retain=True, lwt=None, legacyTopics=())`**

Takes the helpers and subscribes; call from the plugin's initialize().

**`reconfigure(identity, enabled, qos=0, retain=True)`**

Takes changed settings; the next tick moves the topics.

_property_ **`identity()`**

The identity in use; a reconfigure takes effect with the next tick.

_property_ **`enabled()`**

Whether publishing is currently enabled.

_property_ **`available()`**

Whether the OctoPrint-MQTT publish helper is available.

**`publish(topic, payload, retained=None)`**

Sends one message; False when MQTT is off or the broker is unreachable.

**`tick(desired=None, reliable=True)`**

Keeps the broker in step; True when the plugin should republish states.

desired maps config topics to payloads (JSON strings); reliable tells
whether the plugin knows all its entities, so stale configs may go.

**`statusInfo()`**

What the settings dialog shows about the connection.

**`shutdown()`**

Marks the instance offline; nothing is published afterwards.

</details>

#### Functions

<details>
<summary>Functions (6)</summary>

**`slugify(value)`**

Lower-case letters, digits and underscores, as used in topics and ids.

**`cleanTopic(value, default)`**

A topic without wildcards and without surrounding blanks or slashes.

**`defaultInstanceName(appearanceName)`**

The title from Settings &gt; Appearance, else the host name.

**`coerceInt(value, default, low, high)`**

A setting as an int within [low, high]; hand-edited values never raise.

**`coerceFloat(value, default, low, high)`**

A setting as a float within [low, high]; hand-edited values never raise.

**`lwtTopic(globalGet)`**

OctoPrint-MQTT's last-will topic, or None when it publishes none.

</details>

## JavaScript

### `octoprint_temp_eta/static/js/settings_help.js`

"?" help icons in the settings. This file and css/settings_help.css are the same in
all of Ajimaru's plugins except for the prefix, which keeps plugins with different
versions of it from getting in each other's way. The icons come from the help()
macro at the top of the settings template.

<details>
<summary>Members (4)</summary>

**`getBubble()`**

Return the bubble that shows the help text, creating it on first use. It sits in
the body, so neither the dialog's scroll area nor a dimmed section affects it.

**Returns (HTMLElement):** The bubble.

**`placeBubble(icon)`**

Place the bubble above an icon, or below it without enough room above, and keep it
inside the window.

**Parameters**

- `icon` (HTMLElement): The icon whose help is shown.

**`hideHelp()`**

Hide the bubble.

**`showHelp(icon)`**

Show the help text of an icon.

**Parameters**

- `icon` (HTMLElement): The hovered, focused or tapped icon.

</details>

### `octoprint_temp_eta/static/js/temp_eta-mqtt.js`

Shared MQTT settings tab: topic preview, status line and the field adapter.
Keep this file identical in SpoolManagerExtended, TempETA and
MaintenanceManagerProPlus; only NAMESPACE differs. Pure functions run under
Node for the tests.

Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (11)</summary>

**`slugify(value)`**

Same rules as slugify() in mqttcore.py.

**Parameters**

- `value` (any): Instance name or other text.

**Returns (string):** Lower case with `_` for everything else; `octoprint` when empty.

**`cleanTopic(value, fallback)`**

Same rules as cleanTopic() in mqttcore.py.

**Parameters**

- `value` (any): Topic as entered.
- `fallback` (string): Returned when nothing is left.

**Returns (string):** Topic without wildcards and outer slashes.

**`stateTopic(base, instance, append)`**

The plugin's topic root, with or without the instance name.

**Parameters**

- `base` (string): Base topic.
- `instance` (string): Instance name.
- `append` (boolean): Whether to append the instance name.

**Returns (string):** Topic.

**`topicList(base, instance, append, entries)`**

entries: [{suffix, note}]; suffix "" is the state topic itself.

**Parameters**

- `base` (string): Base topic.
- `instance` (string): Instance name.
- `append` (boolean): Whether to append the instance name.
- `entries` (Object[]): Topic suffixes with notes.

**Returns (Object[]):** `{topic, note}` for the topic preview.

**`deviceName(product, instance)`**

Same as Identity.device() in mqttcore.py.

**Parameters**

- `product` (string): Plugin name shown in Home Assistant.
- `instance` (string): Instance name.

**Returns (string):** Device name, e.g. `TempETA (workshop)`.

**`ageText(seconds, t)`**

Describe how long ago something happened.

**Parameters**

- `seconds` (number): Age in seconds.
- `t` (Function): gettext function.

**Returns (string):** "just now", "… s ago", "… min ago" or "… h ago"; empty for invalid input.

**`statusView(status, t)`**

Three badges: state "ok", "warn" or "off" plus a label and an optional detail.

**Parameters**

- `status` (?Object): Status from the plugin API, or null while loading.
- `t` (Function): gettext function.

**Returns (Object):** Badges `plugin`, `broker` and `ha`, each with `state` and `text`.

**`createSettings(ko, options)`**

Knockout adapter the shared tab template binds to.

**Parameters**

- `ko` (Object): Knockout.
- `options` (Object): Adapter options.
- `options.settings` (Function): The plugin's settings observables, or null before load.
- `options.keys` (Object): Setting name for each of KEYS.
- `options.topics` (Function): Returns `[{suffix, note}]` of the plugin's topics.
- `options.fetchStatus` (Function): Returns a promise of `{status, instancePlaceholder}`.
- `[options.available]` (Function): Returns false to disable the whole tab.
- `options.product` (string): Device name in Home Assistant, before the instance.
- `options.defaults` (Object): `{base, prefix}`.
- `options.interval` (Object): `{min, max, step}` of the publish interval.

**Returns (Object):** Computed fields and `refresh()` for the template.

**`setting(key)`**

Return the value of an MQTT setting by its logical key.

**Parameters**

- `key` (string): Logical key, mapped to a setting name by `options.keys`.

**Returns (any):** The setting observable, or null if it is missing.

**`refresh()`**

Load the MQTT status and the instance-name placeholder from the plugin.

**`done()`**

Clear the refreshing flag once the status request has finished.

</details>

### `octoprint_temp_eta/static/js/temp_eta.docs.js`

Non-runtime JSDoc-only file for TempETA frontend.

This file contains typedefs and high-level documentation used solely for
generating JavaScript API docs. It is intentionally separated from the
runtime `temp_eta.js` to avoid modifying code that executes in OctoPrint.

Do NOT import this file at runtime; it exists only for documentation tools.

<details>
<summary>Members (10)</summary>

type **`Heater`**

**Properties**

- `name` (string): heater id (e.g. 'tool0', 'bed')
- `actual` (Function|number|null): current temperature observable or number
- `target` (Function|number|null): target temperature observable or number
- `[cooldownTarget]` (Function|number|null)
- `[etaKind]` (Function|string|null)
- `[_history]` (Array&lt;HeaterHistoryEntry&gt;)
- `[_historyStart]` (number)

type **`HeaterHistoryEntry`**

**Properties**

- `t` (number): epoch seconds of sample
- `a` (number): actual temp
- `[tg]` (number|null): recorded target

type **`PluginSettings`**

**Properties**

- `[color_mode]` (string)
- `[show_in_sidebar]` (boolean)
- `[show_in_navbar]` (boolean)
- `[show_in_tab]` (boolean)
- `[historical_graph_window_seconds]` (number)
- `[debug_logging]` (boolean)

type **`SoundConfig`**

**Properties**

- `enabled` (boolean)
- `volume` (number)
- `files` (Array&lt;string&gt;)

type **`PluginMessage`**

**Properties**

- `type` (string)
- `[heater]` (string)
- `[eta]` (number)
- `[eta_kind]` (string)
- `[cooldown_target]` (number|null)
- `[actual]` (number|null)
- `[target]` (number|null)

</details>

#### `TempETAViewModel`

Documentation stub of the view model; the real methods live in `temp_eta.js`.

<details>
<summary>Members (5)</summary>

**`onSettingsShown(_dialog)`**

Called when the settings dialog is shown.

**Parameters**

- `_dialog` (any): The settings dialog.

**`onDataUpdaterPluginMessage(_plugin, _msg)`**

Handle a plugin message pushed by the backend.

**Parameters**

- `_plugin` (string): Plugin identifier.
- `_msg` (Object): Message payload.

**`getHeaterLabel(_heaterId)`**

Return the display label of a heater.

**Parameters**

- `_heaterId` (string): Heater id such as `tool0` or `bed`.

**Returns (string):** Label.

**`isETAVisible(_eta)`**

Return whether an ETA value should be shown.

**Parameters**

- `_eta` (number): ETA in seconds.

**Returns (boolean):** Whether to show it.

**`getProgressPercent(_heater)`**

Return the heat-up progress of a heater in percent.

**Parameters**

- `_heater` (Object): Heater state.

**Returns (number):** Progress, 0 to 100.

</details>

### `octoprint_temp_eta/static/js/temp_eta.js`

View model for the OctoPrint Temperature ETA plugin: navbar, sidebar, tab, graphs,
sound and toast alerts, settings validation.

Implements OctoPrint issue #469 (temperature countdown/ETA display).
Author: Ajimaru
License: AGPLv3

<details>
<summary>Members (4)</summary>

**`_attrOr($el, name, fallback)`**

Read an attribute from a jQuery element, with a fallback for missing or empty values.

**Parameters**

- `$el` (jQuery): Element to read from.
- `name` (string): Attribute name.
- `fallback` (any): Returned when the attribute is missing or empty.

**Returns (any):** Attribute value or fallback.

**`_notify(type, title, text)`**

Show a PNotify message, or an alert when PNotify is not available.

**Parameters**

- `type` (string): PNotify type, e.g. `success` or `error`.
- `title` (string): Title.
- `text` (string): Message.

**`_toast(type, title, text, delayMs, extraClass)`**

Show a small auto-hiding toast in the top right corner.

**Parameters**

- `type` (string): PNotify type.
- `title` (string): Title.
- `text` (string): Message.
- `[delayMs]` (number): Display time, default 6000 ms.
- `[extraClass]` (string): Extra CSS class for the toast.

**`_confirmAction(title, text, onYes, onNo)`**

Ask for confirmation with OctoPrint's dialog helper, or `confirm()` as fallback.

**Parameters**

- `title` (string): Dialog title.
- `text` (string): Question.
- `onYes` (Function): Called when confirmed.
- `[onNo]` (Function): Called when cancelled.

</details>

#### `TempETAViewModel(parameters)`

View model behind the navbar, sidebar, tab and settings of Temperature ETA.

**Parameters**

- `parameters` (Array): Injected settings, printer state, printer profiles and login state view models.

<details>
<summary>Members (122)</summary>

**`_gettext(msgid)`**

Translate a string with OctoPrint's gettext when available.

**Parameters**

- `msgid` (string): Source string.

**Returns (string):** Translation or the source string.

**`_resolveSettingsRoot()`**

Find the settings object that holds `plugins.temp_eta` and `appearance`; its nesting
differs between OctoPrint versions.

**Returns (?Object):** Settings root.

**`_getSettingsDialogRoot()`**

Return the plugin's settings container, or null before the dialog is rendered.

**Returns (?jQuery):** Settings root element.

**`_bindSettingsIfNeeded()`**

Bind the lazily injected settings template once (custom bindings). It stays
bound when the dialog closes: binding again would repeat every rendered list
inside itself.

**`_getValidationMessages()`**

Read the localized validation messages from the settings template.

**Returns (Object):** Message templates by kind.

**`_formatValidationMessage(template, params)`**

Fill `{name}` placeholders in a validation message.

**Parameters**

- `template` (string): Message with placeholders.
- `[params]` (Object): Values by placeholder name.

**Returns (string):** Message.

**`_clearValidationForInput(inputEl)`**

Remove the error state and message from a settings input.

**Parameters**

- `inputEl` (Element): Input element.

**`_setValidationForInput(inputEl, message)`**

Mark a settings input as invalid and show the message next to it.

**Parameters**

- `inputEl` (Element): Input element.
- `message` (string): Error text.

**`_isEmptyValue(v)`**

**Parameters**

- `v` (any): Value to check.

**Returns (boolean):** True for undefined, null and blank strings.

**`_parseFiniteNumber(v)`**

Parse a finite number.

**Parameters**

- `v` (any): Raw value.

**Returns (?number):** The number, or null.

**`_validateNumberInput(inputEl)`**

Validate one numeric settings input against its min and max attributes.

**Parameters**

- `inputEl` (Element): Input element.

**Returns (boolean):** True when valid.

**`_checkNumberInputs()`**

Check every numeric field of the settings page and mark the invalid ones.

**Returns (Element[]):** The invalid fields.

**`_showSettingsInput(inputEl)`**

Open the settings page and tab of a field and put the cursor into it.

**Parameters**

- `inputEl` (Element): Input element.

**`_blockInvalidSave(event)`**

Keep the save button from working while a number is invalid. OctoPrint's
`onSettingsBeforeSave` cannot do that, its result is ignored.

**Parameters**

- `event` (Event): Click in the settings dialog.

**`_installSettingsValidationHandlers(rootEl)`**

Validate numeric inputs live while the user types and before saving.

**Parameters**

- `rootEl` (Element): Settings container.

**`_bindSettingsWithRetry()`**

Bind the settings template, retrying while OctoPrint is still injecting it.

**`tick()`**

Try to bind the settings template; schedule another attempt if not done
yet.

**`_bindElementOnce(selector, dataFlag, maxAttempts, delayMs)`**

Bind an element that may appear later, once, retrying until it exists.

**Parameters**

- `selector` (string): Element selector.
- `dataFlag` (string): Data attribute that marks the element as bound.
- `[maxAttempts]` (number): Retries, default 10.
- `[delayMs]` (number): Delay between retries, default 100 ms.

**`tick()`**

Bind the element once it exists; retry until the attempts are used up.

**`_ensureSidebarBound()`**

Bind the sidebar wrapper lazily, because OctoPrint may inject it after binding.

**`_throttledEnsureSidebarBound(()`**

`_ensureSidebarBound`, at most once per short interval.

**`_isFrontendDebugEnabled()`**

Reads the setting directly: `_pluginSettings` logs itself, so asking it here
would never end.

**Returns (boolean):** True when the plugin's debug logging setting is on.

**`_debugLog(()`**

Log to the browser console when debug logging is on, rate-limited per key.

**`_mqttHeaters()`**

The MQTT settings tab, shared with other plugins (temp_eta-mqtt.js).

**Returns (string[]):** Heaters of the current printer profile for the MQTT tab.

**`settings()`**

Return the plugin settings view model.

**`topics()`**

List the MQTT topics the plugin publishes, for display in the settings.

**`available()`**

Return whether the plugin is enabled.

**`fetchStatus()`**

Fetch the MQTT status from the plugin's simple API.

**`_getColorMode()`**

**Returns (string):** `bands` (by remaining time) or `status` (fixed colours per state).

**`_readKoString(value, defaultValue)`**

Read a string from a value or observable.

**Parameters**

- `value` (any): Value or observable.
- `defaultValue` (string): Returned for empty values.

**Returns (string):** The string.

**`_readCssVar(name, fallback)`**

Read a CSS custom property (with fallback). Used so the Flot chart,
which paints onto a &lt;canvas&gt; that CSS cannot reach, can pick up the
theme-agnostic grid/label colours defined in temp_eta.less.

**Parameters**

- `name` (string): CSS custom property, e.g. `--temp-eta-grid`.
- `fallback` (string): Returned when the property is not set.

**Returns (string):** Colour value.

**`_getStatusColors()`**

Resolve the configured status colors (with sensible fallbacks). Used
for the historical chart line color so it follows the user's theme.

**Returns (Object):** Colours for `heating`, `cooling` and `idle`.

**`_applyStatusColorVariables()`**

Write the configured status colours into CSS custom properties.

**`_setupExtendedSettingsSubscriptions()`**

Re-apply the status colours whenever the colour settings change.

**`_i18nAttrOr(attrName, fallback)`**

Return a translated string from the i18n element, or the fallback.

**Parameters**

- `attrName` (string): Data attribute holding the string.
- `fallback` (string): Text used when the attribute is missing.

**Returns (string):** The translated or fallback text.

**`_isSoundEnabled()`**

**Returns (boolean):** True when sound alerts are switched on.

**`_isNotificationEnabled()`**

**Returns (boolean):** True when toast notifications are switched on.

**`_isNotificationEventEnabled(eventKey)`**

**Parameters**

- `eventKey` (string): `target_reached` or `cooldown_finished`.

**Returns (boolean):** True when this event shows a toast.

**`_getNotificationTimeoutMs()`**

**Returns (number):** How long a toast stays, in milliseconds.

**`_getNotificationMinIntervalMs()`**

**Returns (number):** Minimum time between two toasts, in milliseconds.

**`_notifyEvent(heaterName, eventKey, displayTargetC)`**

Show a toast for a heater event, respecting the settings and the rate limit.

**Parameters**

- `heaterName` (string): Heater id, e.g. `bed`.
- `eventKey` (string): `target_reached` or `cooldown_finished`.
- `displayTargetC` (number): Target shown in the message, in °C.

**`_isSoundEventEnabled(eventKey)`**

**Parameters**

- `eventKey` (string): `target_reached` or `cooldown_finished`.

**Returns (boolean):** True when this event plays a sound.

**`_getSoundVolume()`**

**Returns (number):** Volume between 0 and 1.

**`_getSoundMinIntervalMs()`**

**Returns (number):** Minimum time between two sounds, in milliseconds.

**`_ensureAudioContext()`**

Create the Web Audio context on first use.

**Returns (?AudioContext):** The context, or null when unsupported.

**`_getStaticSoundUrl(fileName)`**

Build the URL of a sound file shipped with the plugin.

**Parameters**

- `fileName` (string): File in `static/sounds/`.

**Returns (string):** URL.

**`_playSoundFile(fileName)`**

Play a sound file; browsers may block this until the user has interacted with the page.

**Parameters**

- `fileName` (string): File in `static/sounds/`.

**Returns (boolean):** False when playback could not start.

**`_playBeep(opts)`**

Play a short generated beep through Web Audio, the fallback when files cannot play.

**Parameters**

- `[opts]` (Object): Options such as `force` and `volume`.

**`doBeep()`**

Play a short beep unless the audio context is still suspended.

**`_playSoundEvent(heaterName, eventKey)`**

Play the sound for a heater event, respecting the settings and the rate limit.

**Parameters**

- `heaterName` (string): Heater id.
- `eventKey` (string): `target_reached` or `cooldown_finished`.

**`testSound()`**

Settings button: play the test sound, regardless of the master switch, so the
browser unlocks audio playback.

**`testNotification()`**

Settings button: show a sample toast.

**`readKoBool(value, defaultValue)`**

Read a boolean from a value or observable.

**Parameters**

- `value` (any): Value or observable.
- `defaultValue` (boolean): Returned when unreadable.

**Returns (boolean):** The value.

**`readKoNumber(value, defaultValue)`**

Read a finite number from a value or observable.

**Parameters**

- `value` (any): Value or observable.
- `defaultValue` (number): Returned when unreadable.

**Returns (number):** The value.

**`_pluginSettings()`**

Return the plugin's settings observables, preferring a fresh settings root because
OctoPrint may replace it after saving.

**Returns (?Object):** `settings.plugins.temp_eta`.

**`isComponentEnabled(component)`**

**Parameters**

- `component` (string): `navbar`, `sidebar` or `tab`.

**Returns (boolean):** True when that placement is switched on.

**`isProgressBarsEnabled()`**

**Returns (boolean):** True when progress bars are shown.

**`isHistoricalGraphEnabled()`**

**Returns (boolean):** True when the history graph is switched on.

**`getHistoricalGraphWindowSeconds()`**

**Returns (number):** Time span of the history graph, in seconds.

**`isHistoricalGraphVisible(heater)`**

**Parameters**

- `heater` (Object): Heater model.

**Returns (boolean):** True when the graph for this heater has data to show.

**`_recordHeaterHistory(heaterObj, tsSec, actualC, targetC)`**

Add a sample to a heater's client-side graph buffer, pruned to the graph window.

**Parameters**

- `heaterObj` (Object): Heater model.
- `tsSec` (number): Sample time in epoch seconds.
- `actualC` (number): Measured temperature in °C.
- `targetC` (?number): Target temperature in °C.

**`_resetHistoricalGraphState(info)`**

Clear all graph buffers, e.g. after the history was reset on the server.

**Parameters**

- `[info]` (Object): Details of the reset message.

**`_isHeaterHeatingNow(etaValue, actualC, targetC)`**

Decide whether a heater is still heating; idle covers no target and at or above target.

**Parameters**

- `etaValue` (?number): Current ETA.
- `actualC` (number): Measured temperature in °C.
- `targetC` (number): Target in °C.

**Returns (boolean):** True while heating.

**`_isCooldownGoalReached(actualC, goalC, mode)`**

Decide whether a heater that is off has cooled down to its goal. Uses the same
limits as the backend: in threshold mode the hysteresis is added to the goal,
in ambient mode the goal already contains it.

**Parameters**

- `actualC` (number): Measured temperature in °C.
- `goalC` (?number): Cool-down goal in °C.
- `mode` (?string): `threshold` or `ambient`.

**Returns (boolean):** True once the goal is reached.

**`_displayTemp(tempC)`**

Convert a stored °C value into the user's active display unit so the
Flot axis matches the rest of the plugin (°C or °F).

**Parameters**

- `tempC` (number): Temperature in °C.

**Returns (?number):** Value in the display unit, or null.

**`_renderHistoricalGraph(heaterObj)`**

Render (or update) the per-heater Flot temperature-history chart.
Replaces the previous hand-rolled SVG graph with OctoPrint's bundled
Flot library, matching the look of the OctoPrint-PandaBreath chart.

**Parameters**

- `heaterObj` (Object): Heater model with its graph buffer.

**`formatETA(seconds)`**

Format seconds into a human-readable countdown string.

**Parameters**

- `seconds` (number): Seconds until target (positive number)

**Returns (string):** Formatted ETA like "M:SS", or "H:MM:SS" for ETAs of an hour or more (long cool-downs), or "--:--" if unknown

**`pad(n)`**

Pad a number below ten with a leading zero.

**Parameters**

- `n` (number): Number to pad.

**Returns (string):** Two-digit number.

**`_getTempDisplayMode()`**

**Returns (string):** The temperature display setting; `octoprint` follows OctoPrint.

**`_getShowFahrenheitAlso()`**

**Returns (boolean):** OctoPrint's "show Fahrenheit too" appearance setting.

**`formatTempDisplay(temp)`**

Format a temperature in the display unit, like OctoPrint does.

**Parameters**

- `temp` (number): Temperature in °C.

**Returns (string):** Display text.

**`_cToF(celsius)`**

**Parameters**

- `celsius` (number): Temperature in °C.

**Returns (number):** Temperature in °F.

**`_fToC(fahrenheit)`**

**Parameters**

- `fahrenheit` (number): Temperature in °F.

**Returns (number):** Temperature in °C.

**`_cDeltaToF(deltaC)`**

Delta conversions (used for settings like threshold_start which represent
a temperature difference, not an absolute temperature).

**Parameters**

- `deltaC` (number): Difference in °C.

**Returns (number):** Difference in °F.

**`_fDeltaToC(deltaF)`**

**Parameters**

- `deltaF` (number): Difference in °F.

**Returns (number):** Difference in °C.

**`_effectiveThresholdUnit()`**

**Returns (string):** `c` or `f`: the unit the heating threshold is entered in.

**`onDataUpdaterPluginMessage(plugin, data)`**

Handle incoming plugin messages delivered by OctoPrint's data updater.

**Parameters**

- `plugin` (string): plugin identifier (should be "temp_eta")
- `data` (Object): plugin message payload
- `data.type` (string): message type (e.g. 'history_reset','settings_reset','heater_update')
- `[data.heater]` (string): heater id when applicable (e.g. 'tool0','bed')
- `[data.eta]` (number): ETA in seconds when provided
- `[data.eta_kind]` (string): kind of ETA ('linear','exponential',...)
- `[data.cooldown_target]` (number|null)
- `[data.actual]` (number|null)
- `[data.target]` (number|null)

**Returns (void):**

**`_effectiveDisplayTargetC(heater)`**

Target shown for a heater: the heating target, or the cool-down target while cooling.

**Parameters**

- `heater` (Object): Heater model.

**Returns (number):** Target in °C, or NaN.

**`formatTempPair(heater)`**

Format "actual / target" for a heater.

**Parameters**

- `heater` (Object): Heater model.

**Returns (string):** Display text.

**`isETAVisible(eta)`**

Determine whether an ETA value should be considered visible.

**Parameters**

- `eta` (number|null|undefined): ETA in seconds (may be null/undefined)

**Returns (boolean):** true if ETA should be shown to the user

**`getETAClass(heater)`**

CSS class of a countdown: colour band by remaining time, or the state colour.

**Parameters**

- `heater` (Object): Heater model.

**Returns (string):** Class name.

**`isProgressVisible(heater)`**

Progress helpers (percent to target).

We intentionally compute this client-side from actual/target to keep the
backend payload small and robust across profiles/heaters.

**`isTabProgressVisible(heater)`**

**Parameters**

- `heater` (Object): Heater model.

**Returns (boolean):** True when the tab shows a progress bar for this heater.

**`getProgressPercent(heater)`**

Progress from the start temperature to the target.

**Parameters**

- `heater` (Object): Heater model.

**Returns (number):** Percent from 0 to 100.

**`getProgressBarClass(heater)`**

**Parameters**

- `heater` (Object): Heater model.

**Returns (string):** CSS class of the progress bar.

**`getHeaterLabel(heaterName)`**

Return a user-facing label for a heater id.

**Parameters**

- `heaterName` (string): heater identifier (e.g. 'tool0','bed')

**Returns (string):** localized label

**`getHeaterIdleText(heater)`**

Return the localized idle text for a heater (e.g. 'Idle' or 'Cooling').

**Parameters**

- `heater` (Heater): heater object

**Returns (string):** localized idle text

**`getHeaterIdleClass(heater)`**

**Parameters**

- `heater` (Object): Heater model.

**Returns (string):** CSS class for a heater without countdown.

**`sortHeaters(heaters)`**

Sort heaters: tools first in number order, then bed, then chamber.

**Parameters**

- `heaters` (Object[]): Heater models.

**Returns (Object[]):** Sorted copy.

**`getHeaterIcon(heaterName)`**

**Parameters**

- `heaterName` (string): Heater id.

**Returns (string):** Font Awesome icon class.

**`_applyComponentVisibility()`**

Show or hide navbar, sidebar and tab according to the settings and the heaters known.

**`_setupVisibilitySubscriptions()`**

Re-apply the placement visibility whenever a related setting changes.

**`onBeforeBinding()`**

OctoPrint callback; nothing to do before binding.

**`_forceRenderAllGraphs()`**

Force a re-render of every heater chart, bypassing the per-heater
throttle. Used when the history sub-tab becomes visible so Flot can
measure the now-laid-out container even without a temperature update.

**`_debouncedForceRenderAllGraphs()`**

Debounced wrapper around _forceRenderAllGraphs for high-frequency
triggers (window resize). Resize fires many events per second and
_forceRenderAllGraphs bypasses the per-heater render throttle, so
without debouncing each event would force a full, expensive Flot
re-render and cause UI jank. Coalesce bursts into a single redraw.

**`onAfterBinding()`**

OctoPrint callback: set up visibility, subscriptions and graph re-rendering.

**`onSettingsShown()`**

OctoPrint callback: bind and check the settings page, refresh the MQTT tab.

</details>
