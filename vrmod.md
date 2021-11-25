Bindings to access VR from lua.

## Methods
### `self:get_controllers()`
Returns a list of device indices for the active controllers.
### `self:get_position(index)`
Returns the position for a given device index.
### `self:get_rotation(index)`
Returns the rotation for a given device index.
### `self:get_left_stick_axis()`
Returns a `Vector2f`.
### `self:get_right_stick_axis()`
Returns a `Vector2f`.
### `self:get_current_eye_transform()`
### `self:get_current_projection_matrix()`
### `self:get_standing_origin()`
### `self:get_action_set()`
### `self:get_active_action_set()`
### `self:get_action_trigger()`
### `self:get_action_grip()`
### `self:get_action_joystick()`
### `self:get_action_joystick_click()`
### `self:get_action_a_button()`
### `self:get_action_b_button()`
### `self:get_left_joystick()`
Returns a `vr::VRInputValueHandle_t`. To be used in `self:is_action_active` as the `source`.
### `self:get_right_joystick()`
Returns a `vr::VRInputValueHandle_t`. To be used in `self:is_action_active` as the `source`.
### `self:get_right_joystick()`
### `self:is_using_controllers()`
Returns `true` if the user has issued any inputs to the controllers within the last 10 seconds.
### `self:is_hmd_active()`
Returns `true` if the user currently has their VR headset on.
### `self:is_action_active(action, source)`
Returns `true` if the `action` belonging to `source` is active. 

Active meaning that the user is e.g. holding the A button down if the A button was the `action`.