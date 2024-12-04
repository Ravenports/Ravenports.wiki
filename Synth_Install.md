# Instructions to install Synth for FreeBSD AMD64

## Step 1.  Install rvn on FreeBSD

Follow the binary packages [instructions](https://github.com/Ravenports/Ravenports/wiki/quickstart-df) of the [Quickstart guide for DragonFly/FreeBSD/MidnightBSD users](https://github.com/Ravenports/Ravenports/wiki/quickstart-df) to install the rvn package manager.

The current catalog have been downloaded during the procedure.

## Step 2.  Install synth
```
/raven/sbin/rvn install -y synth
```

## Step 3.  Update search paths 

Set ~/.profile, ~/.cshrc, etc files to add "/raven/bin" to the PATH environment variable.  


# Final Notes

You should be able to use Synth to build FreeBSD ports as before.
The configuration files will be at /raven/etc/synth directory now.
