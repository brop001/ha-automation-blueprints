# Home Assistant automation blueprints

## Migrate existing automations

1. Back up Home Assistant. Check an existing automation in YAML view for its use_blueprint.path. For example, brop/chameleon_button_clicks.yaml points to /config/blueprints/automation/brop/chameleon_button_clicks.yaml.
2. Download this repository via Code → Download ZIP. Extract it and copy the YAML files inside brop over the files at the paths your automations already use. Preserve capitalization and compare any local edits made since the original export.
3. In Developer tools → YAML, check configuration and reload Automations when no important automation is running. Trigger a representative automation and check its trace. To roll back, restore the previous files at the same paths and reload.
4. For compatible future updates use Settings → Automations & scenes → Blueprints → ⋮ → Re-import blueprint. For new installations paste an individual GitHub YAML file URL into Import blueprint.

## Blueprints

- [Motion Light - Day Night Midnight (Zigbee2MQTT)](brop/Motion_Light_Dim_Off_Zigbee2MQTT_SN_ZB03_Clear_Fix.yaml)
- [SONOFF SNZB-01P Scene Switch](brop/SONOFF_SNZB-01P_Scene_Switch_Zigbee2MQTT_Blueprint.yaml)
- [IKEA BILRESA – kétizzós állólámpa (Matter távirányító)](brop/bilresa_two_bulbs.yaml)
- [IKEA BILRESA – kétizzós állólámpa (HACS · IKEA BILRESA)](brop/bilresa_two_bulbs_v2.yaml)
- [Chameleon Button - Clicks](brop/chameleon_button_clicks.yaml)
- [Chameleon Button - Smooth Dimming](brop/chameleon_button_dimmer.yaml)
- [IKEA TRADFRI E1743 - Smooth Dimming (ZHA)](brop/ikea_tradfri_smooth_dimmer.yaml)
- [Motion Light - Day Night Midnight](brop/motion_light_dim_off.yaml)
- [Motion Light - Simple Timer](brop/motion_light_simple_timer.yaml)
- [Zigbee Scene Switch 1 button](brop/zigbee_scene-switch-1-button.yaml)
- [Zigbee Scene Switch 2 button](brop/zigbee_scene-switch-2-button.yaml)
- [Zigbee Scene Switch 3 button](brop/zigbee_scene-switch-3-button.yaml)
- [Zigbee Scene Switch 4 button](brop/zigbee_scene-switch-4-button.yaml)
