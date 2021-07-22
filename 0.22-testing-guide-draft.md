# Testing Guide: Bitcoin Core 0.22 Release Candidate

This document outlines some of the upcoming Bitcoin Core 0.22 release changes and provides steps on how to test these changes.

## Why We Need You

[blurb about major changes, link to any blogs/docs explaining major changes and features].

- torv2 support removed
- add support for ip2 (blog for this? link to explanation of what ip2 is?)
- support for hardware wallets with core (external signers)
- guix build system (blog/article about why? explanation of guix)

minor changes

- lots of rpc updates (how much testing is needed for these?)
- filesystem changes (moving away from .dat to .json)
- natpmp option

## Preparation

#### 1. Grab Latest Release Candidate

**Current Release Candidate:** [Bitcoin Core 0.22rc1](https://github.com/bitcoin/bitcoin/releases/tag/v0.22.0rc1) [(changelog)](https://github.com/bitcoin-core/bitcoin-devwiki/wiki/0.22.0-Release-Notes-Draft)

There are two ways to grab the latest release candidate: pre-compiled binary or source code.
The source code for the latest release can be grabbed from here: [latest release source code](https://github.com/bitcoin/bitcoin/releases/tag/v0.22.0rc1).

If you want to use a binary, make sure to grab the correct one for your system. There are individual binaries for [macOS](https://bitcoincore.org/bin/bitcoin-core-0.22.0/test.rc1/bitcoin-0.22.0rc1-osx64.tar.gz), [Linux](https://bitcoincore.org/bin/bitcoin-core-0.22.0/test.rc1/bitcoin-0.22.0rc1-x86_64-linux-gnu.tar.gz), [Arm (64 bit)](https://bitcoincore.org/bin/bitcoin-core-0.22.0/test.rc1/bitcoin-0.22.0rc1-aarch64-linux-gnu.tar.gz), [Arm (32 bit)](https://bitcoincore.org/bin/bitcoin-core-0.22.0/test.rc1/bitcoin-0.22.0rc1-arm-linux-gnueabihf.tar.gz), and [RISC-V](https://bitcoincore.org/bin/bitcoin-core-0.22.0/test.rc1/bitcoin-0.22.0rc1-riscv64-linux-gnu.tar.gz).

#### 2. Compile Release Candidate

**If you grabbed a binary, skip this step.**

Before compiling, make sure that your system has all the right dependencies installed. As this guide utilizes the Bitcoin Core GUI, you must compile support for the GUI and have the `qt5` dependency already installed. To test the new wallet changes, make sure that you installed the `sqlite3` dependency. Here are some guides to compile Bitcoin Core from source for [UNIX/Linux](https://github.com/bitcoin/bitcoin/blob/master/doc/build-unix.md), [macOS](https://github.com/bitcoin/bitcoin/blob/master/doc/build-osx.md), [Windows](https://github.com/bitcoin/bitcoin/blob/master/doc/build-windows.md), [FreeBSD](https://github.com/bitcoin/bitcoin/blob/master/doc/build-freebsd.md), [NetBSD](https://github.com/bitcoin/bitcoin/blob/master/doc/build-netbsd.md), and [OpenBSD](https://github.com/bitcoin/bitcoin/blob/master/doc/build-openbsd.md).

#### 3. Create a new data directory
We will be creating and supplying a new data directory for our node to run from. Starting from the root of your Bitcoin release candidate directory, make yourself the new testing data directory with:

``` bash
mkdir /tmp/22-rc-test
```

This will ensure you aren't using any old data and that you can easily access it. We'll nuke it when this is all over.

---

## Testing Tor Changes

[background story on tor]

Going forward, Tor v2 is no longer supported in Bitcoin Core. Here we will test that Bitcoin Core ignores v2 hidden services and instead connects exclusively to Tor v3

[steps for testing]

## Testing IP2

[background story on ip2]

You can now run Bitcoin Core as a I2P service! Here we will testing starting and connecting to other nodes as an I2P

[steps for testing]

## Testing Wallet Changes

[background story on using hw wallets with core]

External signers (hardware wallets) can now be used directly with Bitcoin Core. This can be done over RPC or through the GUI.

[steps for testing rpc - do any wallets support this?]

[steps for installing an HWI]
[steps for testing in the UI]

## Testing RPC Changes

- test `setban` rpc as it tests for a regression in 0.21.0 and also tests the file system changes (json vs .dat file)
- test getnodeaddresses as this should also test that for tor, i2p changes
- test bip 350 changes for address format changes

## Testing GUIX builds

[backstory for guix builds]

This is for the more adventerous among you! If you want to test Bitcoin Core's new build system, you can follow the guide at [link]. At a high level, this will involve:

[summarized steps]

## The Most Important Step

Thank you for your help in making Bitcoin as robust as it can be. Please remember to add a comment on [v0.22.0 testing issue detailing](https://github.com/bitcoin/bitcoin/issues/):

1. Your hardware and operating system
1. Which release candidate you tested and whether you compiled from source or used a binary (e.g. 0.22rc1 binary or 0.22rc1 compiled from source)
1. What you tested (e.g., created a descriptor wallet, connected over Torv3, ran through the anchors test, your favorite features)
1. Any other relevant findings

**Don't be shy about leaving a comment even if everything worked as expected!** We want to hear from you and so it doesn't count unless you leave some feedback.

Thanks for your contribution and for taking the time to make Bitcoin awesome.



## Testing issue template

```
Link to announcement:

    rc5: https://lists.linuxfoundation.org/pipermail/bitcoin-core-dev/2021-January/000096.html
    rc3: https://lists.linuxfoundation.org/pipermail/bitcoin-core-dev/2020-December/000095.html
    rc2: https://lists.linuxfoundation.org/pipermail/bitcoin-core-dev/2020-November/000094.html

Let us know which version you tested on which operating system.

If you find an issue, please search Github for known issues first and then open a new Github issue. This meta issue should not be used to report bugs, as a single thread makes it impossible to track more than one topic.

See Release Notes for a list of changes, and testing reports for earlier releases (v0.19.0), for an idea what to test.

Release schedule: #18947
```

