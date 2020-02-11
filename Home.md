Welcome to the frcsim2020 wiki!

![](https://prateeksahay.com/img/frcsim.gif)

Follow the README to install and run the simulator. Here are some additional assets you can download to make it look right:
  - [Field 3D model](https://www.dropbox.com/s/1p1i1cbpkj8jp9x/field2020.wrl?dl=0)
  - [Robot 3D model](https://www.dropbox.com/s/ksr9qn4lipebdw8/vehicle2020.wrl?dl=0)
  - [Game piece 3D model](https://www.dropbox.com/s/crgws9oz5v3tcpp/gamepiece2020.wrl?dl=0)
  - [Helvetica font](https://www.dropbox.com/s/2a4qm5csm96wcku/helvetica.ttf?dl=0)

You will also need to adjust the following parameters in your config file to let the sim know where you downloaded each one of these files:
```yaml
sim:
  assets:
    fieldModelFile: "/your/path/to/field2020.wrl"         # Path to 3D WRL model of the field
    vehicleModelFile: "/your/path/to/vehicle2020.wrl"     # Path to 3D WRL model of the vehicle
    gamePieceModelFile: "/your/path/to/gamepiece2020.wrl" # Path to 3D WRL model of the game piece
    fontFile: "/your/path/to/helvetica.ttf"               # Path to font file for HUD text
```