The Input.yml file in the Config folder is where all input bindings are placed. They can be in one of any of the following formats (or mixed between bindings):
```yaml
Forward:
    - !Keyboard W
    - !Gamepad DpadUp
Backward:
    Keyboard: S
    Gamepad: DpadUp
Jump:
    Keyboard: !Keyboard Space
    Gamepad: !Gamepad DpadUp
```

Note that Gamepad support is not implemented yet, just used for example.