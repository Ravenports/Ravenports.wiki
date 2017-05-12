# Quickstart guide for DragonFly testing

Ravenports is not ready for prime-time just yet.  It has matured to the point that DragonFly-CURRENT users can install and user it for evaluation and test purposes.  Ravenports requires bootstrapping on each supported platform.  Currently it has only been bootstrapped for DragonFly, so testing is not available on other platforms yet.

## Quickstep 1.  Configure host pkg(8) to install Ravenports

Create /usr/local/etc/pkg/repos/01_testraven.conf with these contents:
```
Testraven: {
    url      : http://muscles.dragonflybsd.org/misc/Ravenports/${ABI},
    priority : 0,
    enabled  : yes
}
```

## Quickstep 2. Fetch repository information
```
pkg upgrade -r Testraven
```

## Quickstep 3. Install Ravenports metaport
```
pkg install -r Testraven -y ravenports-single-dragonfly
```

## Quickstep 4. Configure Ravenadm
```
/raven/bin/ravenadm configure
```
The default configuration should be okay.  Just hit RETURN key.

## Quickstep 5. Get latest version of ravenports
```
/raven/bin/ravenadm update-ports
```
