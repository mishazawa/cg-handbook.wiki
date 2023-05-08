# Houdini

##### Convert `.hipnc` to `.hip`

```sh
# non-commercial proj
opscript -G -r / > $TEMP/temp.cmd;

# commercial proj
cmdread $TEMP/temp.cmd;
```

##### Seamless cos/sin 

```sh
cos($F * 360 / $RFEND )
sin($F * 360 / $RFEND )
```