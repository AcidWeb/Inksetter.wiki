To add a profile for a new device, edit the following file: [inksetter/imaging/profiles.toml](https://github.com/AcidWeb/Inksetter/blob/master/inksetter/imaging/profiles.toml)

Its syntax should be self-explanatory.  
Most B/W devices will require only `width` and `height`.  
Devices with Kaleido 3 screen additionally need: `base = "kaleido"`.  

All available profile options and their default settings are documented [here](https://github.com/AcidWeb/Inksetter/blob/master/inksetter/imaging/profiles.py).