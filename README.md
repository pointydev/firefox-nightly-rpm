# firefox-nightly (DEPRECATED)

![⚠️ Status: Deprecated](https://img.shields.io/badge/⚠️_Status-Deprecated-red?style=flat-square)
[![⚡️ Powered By: Copr](https://img.shields.io/badge/⚡️_Powered_by-COPR-blue?style=flat-square)](https://copr.fedorainfracloud.org/)
![📦 Architecture: x86_64](https://img.shields.io/badge/📦_Architecture-x86__64-blue?style=flat-square)
[![Latest Version](https://img.shields.io/badge/dynamic/json?color=blue&label=Version&query=builds.latest.source_package.version&url=https%3A%2F%2Fcopr.fedorainfracloud.org%2Fapi_3%2Fpackage%3Fownername%3Dpointy%26projectname%3Dfirefox-nightly%26packagename%3Dfirefox-nightly%26with_latest_build%3DTrue&style=flat-square&logo=firefoxbrowser&logoColor=blue)](https://copr.fedorainfracloud.org/coprs/pointy/firefox-nightly/package/firefox-nightly/)
[![Copr build status](https://copr.fedorainfracloud.org/coprs/pointy/firefox-nightly/package/firefox-nightly/status_image/last_build.png)](https://copr.fedorainfracloud.org/coprs/pointy/firefox-nightly/package/firefox-nightly/)

## ⚠️ DEPRECATED: Switch to Mozilla's Official RPM Repository

**This unofficial Copr repository is deprecated** in favour of [Mozilla's official Firefox RPM repository](https://support.mozilla.org/kb/manually-install-firefox-linux#w_install-firefox-rpm-package-for-fedora-based-rhel-and-its-derivations-recommended). Updates from this Copr may stop in the future without notice - please switch to Mozilla's official RPM repository now using the instructions below.

A deprecated unofficial RPM package of [Firefox Nightly](https://www.mozilla.org/en-US/firefox/nightly) designed for [Fedora](https://getfedora.org).

## Switching to Mozilla's Official RPM Repository

Do not install this unofficial Copr package. The commands below switch to **Mozilla's official RPM repository** (`packages.mozilla.org`), maintained directly by Mozilla.

For full documentation - including older DNF versions (Fedora <41, RHEL/Rocky/Alma <10), language packs (`firefox-nightly-l10n-*`), and troubleshooting - see [Mozilla's official RPM installation documentation](https://support.mozilla.org/kb/manually-install-firefox-linux#w_install-firefox-rpm-package-for-fedora-based-rhel-and-its-derivations-recommended).

1. Remove this unofficial Copr repository.

```Shell
sudo dnf copr remove pointy/firefox-nightly
```

2. Add **Mozilla's official RPM repository** (DNF5 - Fedora 41+, RHEL/Rocky/Alma 10+).

```Shell
sudo dnf config-manager addrepo --id=mozilla --set=baseurl=https://packages.mozilla.org/rpm/firefox --set=gpgkey=https://packages.mozilla.org/rpm/firefox/signing-key.gpg --set=gpgcheck=1 --set=repo_gpgcheck=0 --set=priority=10
```

> **Note:** `repo_gpgcheck=0` deactivates the signature of metadata with GPG. However, this is safeguarded instead by HTTPS and package signatures (`gpgcheck=1`).

3. Refresh metadata and switch in-place to Mozilla's official `firefox-nightly` package.

```Shell
sudo dnf makecache --refresh
sudo dnf distro-sync firefox-nightly
```

*(For a fresh install instead of switching from this Copr, run `sudo dnf install firefox-nightly`.)*

### ⚠️ Profile Migration Note

Mozilla's official RPM installs to `/usr/lib/firefox-nightly` instead of `/opt/firefox-nightly`, so Firefox Nightly may create a new default profile on first launch. Your existing profile data is not deleted - open `about:profiles`, locate your previous profile, and set it as the default profile again.

## About the Application

Get a sneak peek at our next generation web browser, and help us make it the best
browser it can be: try Firefox Nightly.

Nightly is an unstable testing and development platform. By default, Nightly
sends data to Mozilla - and sometimes our partners - to help us handle problems
and try ideas.

Note: Firefox Nightly will update approximately once or twice a day.

Bugs related to Firefox Nightly should be reported directly to Mozilla: [https://bugzilla.mozilla.org](https://bugzilla.mozilla.org)

Based on: [https://github.com/the4runner/firefox-dev](https://github.com/the4runner/firefox-dev)

## ⚠️ Special Note

This is just an RPM packaging for the said software and does not include any licenses of its own. The only additional file included is the `.desktop` file written based on the original executable from the Firefox Release Channel (default).
