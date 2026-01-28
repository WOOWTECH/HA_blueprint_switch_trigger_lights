# Multi-Switch Toggle Control Blueprint (Switch Trigger Lights)

A Home Assistant automation blueprint that uses multiple switches to control multiple toggle-compatible entities (lights, switches, input booleans) simultaneously.

## Overview

This blueprint allows you to easily set up automation based on switch states:
- When any trigger switch changes state, automatically toggle all target entities
- Supports many-to-many switch and device mapping

## Features

- **Multi-Switch Support**: Configure multiple trigger switches; any state change triggers the automation
- **Multi-Device Control**: Control multiple `light`, `switch`, or `input_boolean` devices simultaneously
- **Time Conditions**: Set time ranges and days of the week when automation is active
- **Global Condition**: Support for additional global conditions for more precise control logic
- **Clean Design**: Focused on core functionality, stable and reliable

## Requirements

- Home Assistant 2024.6.0 or later

## Installation

### Option 1: Auto Import (Recommended)

1. Go to **Settings** > **Automations & Scenes** > **Blueprints**
2. Click **Import Blueprint**
3. Enter the blueprint URL: https://github.com/WOOWTECH/HA_blueprint_switch_trigger_lights/blob/main/switch_trigger_lights.yaml

### Option 2: Manual Installation

1. Download the `switch_trigger_lights.yaml` file
2. Copy it to your Home Assistant `/config/blueprints/automation/woowtech/` directory
3. Reload blueprints: **Settings** → **Automations & Scenes** → **Blueprints** → **Reload**

## Configuration

### Required Settings

| Setting | Description |
|---------|-------------|
| Switch Entities | Select switches that trigger the automation (multiple selection supported) |
| Target Entities | Select devices to control (multiple selection supported) |

### Optional Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Start Time | 00:00:00 | Start time when automation is active |
| End Time | 23:59:59 | End time when automation is active |
| Active Days | All days | Select which days of the week the automation is active |
| Global Conditions | None | Add additional condition checks |

## Usage Examples

### Example 1: Three-Way Switch for Bedroom Lights

- **Trigger Switches**: Bedside switch, Door switch
- **Target Devices**: Bedroom main light, Bedside lamp
- **Effect**: Press any switch to toggle both bedroom main light and bedside lamp simultaneously

### Example 2: Master Switch for Multiple Zones

- **Trigger Switches**: Entry master switch
- **Target Devices**: Living room light, Dining room light, Hallway light
- **Effect**: Press the entry master switch to toggle all three zone lights simultaneously

### Example 3: Night Mode Switch

- **Trigger Switches**: Night mode switch
- **Target Devices**: Hallway night light, Stairway light
- **Start Time**: 20:00:00
- **End Time**: 08:00:00
- **Effect**: Night mode switch only controls night lights during 20:00-08:00

## FAQ

### Q: Why isn't my device being triggered?

Please check:
1. Is the trigger switch state changing correctly? (Developer Tools → States)
2. Is the current time within the configured active time range?
3. Is today one of the configured active days?
4. Are the additional global conditions met?

### Q: Can I control different types of devices simultaneously?

Yes. This blueprint supports controlling `light`, `switch`, and `input_boolean` device types simultaneously.

### Q: What is Global Condition?

Global Condition allows you to add additional condition checks, such as: only execute when a specific input_boolean is on, only execute when a certain scene is active, etc.

### Q: What is the trigger mechanism?

When any trigger switch changes state (on to off, or off to on), the automation is triggered and uses the `toggle` service to switch the target devices' states.

## License

MIT License - WOOW TECH CO., LTD.
