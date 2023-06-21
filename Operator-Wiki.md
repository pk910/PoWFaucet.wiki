This operator wiki describes the v2 version of the faucet.

To install & configure v1, check out the [Operator Wiki (Legacy V1)](https://github.com/pk910/PoWFaucet/wiki/Operator-Wiki-(Legacy-V1))

# Installing the faucet
## Use Release with local NodeJS

You can download packaged releases of the faucet from the [Releases Page](https://github.com/pk910/PoWFaucet/releases).

You need a machine with [NodeJS](https://nodejs.org/en) `>= 14` installed.

Download `powfaucet-server-all.tar.gz` from the latest release and run the following commands to start the faucet:
```
tar -xfz powfaucet-server-all.tar.gz
./run-faucet.sh
```

For windows, download & extract `powfaucet-server-all.zip` from the latest release and run `run-faucet.bat`.

After doing the above commands, you should be able to access the faucet via http://localhost:8080

The faucet server process needs to run all the time, so I suggest running it in a `screen` session or `systemd` daemon.

When the faucet is started the first time, it creates a copy of the example configuration at `faucet-config.yaml`. Some settings are individualized by random values for your security (`faucetSecret`, `ethWalletKey`).
Read through the configuration file to customize the faucet for your needs.

The configuration is also described more detailed in this wiki.

## User all-in-one executable from Release

There are also distribution specific all-in-one executables available for windows and linux. These executables are basically standalone nodejs binaries with the faucet scripts and the static folder baked in. There is no local NodeJS installation required to run these executables.\
This works fine for testing environments, but I recommend using a locally installed NodeJs for better performance.


## Build from source

To build the faucet from source, you need a machine with git & [NodeJS](https://nodejs.org/en) `>= 14` installed. The OS doesn't really matter. I'm testing on debian & windows, but I'm pretty sure others work too.

Clone the repository, install dependencies & start the faucet:
```
git clone https://github.com/pk910/PoWFaucet.git
cd PoWFaucet
npm install
npm run start
```

After doing the above commands, you should be able to access the faucet via http://localhost:8080

The faucet server process needs to run all the time, so I suggest running it in a `screen` session or `systemd` daemon.

When the faucet is started the first time, it creates a copy of the example configuration at `faucet-config.yaml`. Some settings are individualized by random values for your security (`faucetSecret`, `ethWalletKey`).
Read through the configuration file to customize the faucet for your needs.

The configuration is also described more detailed in this wiki.

## Use docker image

I'm maintaining a docker image for this faucet: [pk910/powfaucet](https://hub.docker.com/r/pk910/powfaucet)

There are various images available:
* `v2-stable`: The latest v2.x.x release
* `v2-latest`: That latest `master` branch version (automatically built)
* `v2.x.x`: Version specific images for all v2.x.x releases.

Follow these steps to run the docker image:
1. Create a new directory that will be used for persistent faucet data
   ```
   mkdir faucet-data
   cd faucet-data
   ```
2. Create default config
   ```
   docker run -u $UID:$GID -v $(pwd):/config pk910/powfaucet:v2-stable --datadir=/config --create-config
   ```
   this shoould create a copy of the example config called `faucet-config.yaml`

2. Edit `faucet-config.yaml` and prepend /config/ to `database.file`, `faucetLogFile` & `faucetPidFile` (ensure they're persisted outside of the container and not lost on updates)
   ```
   nano faucet-config.yaml
   ```
   > database:\
   > &nbsp;&nbsp;driver: "sqlite"\
   > &nbsp;&nbsp;file: "/config/faucet-store.db"\
   > faucetLogFile: "/config/faucet-events.log"\
   > faucetPidFile: "/config/faucet-pid.txt"

   Also change `ethRpcHost` to use a more reliably RPC host (Infura, Alchemy, ...) and configure the faucet modules for your needs.
3. Start the container
   ```
   docker run -d --restart unless-stopped --name=powfaucet -v $(pwd):/config -p 8080:8080 -it pk910/powfaucet:v2-stable --datadir=/config
   ```

You should now be able to access the faucet via http://localhost:8080

read logs:

`docker logs powfaucet --follow`

stop container:

`docker rm -f powfaucet`

# Reloading & Restarting the faucet

Most configuration settings can be changed without needing to restart the faucet process.

This is helpful because restarting the process leads to a a high number of session re-connects and might even result in a loss of rewards when loosing connectivity in time-critical situations (eg. a few secs before session timeout).

To reload the configuration without restarting, you need to send a `SIGUSR1` signal to the faucet process.

You can use the following command in combination with the `faucetPidFile` configuration to reload the faucet config of a running instance:
```
kill -SIGUSR1 $(cat ./faucet-pid.txt)
```

The faucet should reload the config file and print something like this when receiving the signal:
`# Received SIGURS1 signal - reloading faucet config`

However, all session progress is restored from the database when the server restarts. Nothing is lost, so it's not super critical to restart the faucet process when you need to do it.

# Run it behind a webserver
For productive setups I suggest using a more complex webserver than the built in low-level static server, because it does not support ssl, caching and stuff.

To setup the faucet with a proper webserver, you just need to point the document root to the /static folder of the faucet and forward websocket (Endpoint: /pow) and api (Endpoint: /api) calls to the faucet process.

See a more detailed description and example configs for apache & nginx here: [docs/webserver-setup.md](https://github.com/pk910/PoWFaucet/blob/master/docs/webserver-setup.md)

# Distribute ERC20 tokens

The faucet allows distributing standard ERC20 tokens instead of native network tokens.

To enable this functionality, you need to configure the following settings:

  * `faucetCoinType`: Set this to 'erc20'
  * `faucetCoinContract`: Set this to the address of the ERC20 token contract

The faucet uses a standard ERC20 abi to transfer funds via the `transfer` call.
The number of decimals and balances are requested via `decimals` / `balanceOf`.

Be aware that most amount-related configuration options of the faucet are based on uint values ("wei") and are set to work with the native token and 18 decimal places.\
For custom tokens with a different number of decimals, you probably need to change these settings to reflect the intended values for your token.

# Faucet drop amount

The default drop amount can be configured via the `maxDropAmount` & `minDropAmount` settings:
```
# min/max drop amount (max is the default if no module lowers it)
maxDropAmount: 1000000000000000000 # 1 ETH
minDropAmount: 10000000000000000 # 0.01 ETH
```

By default, the faucet drops the amount specified by `maxDropAmount`, but faucet modules may change the drop size according to their protection logic. The final drop size is limited by the min/max amounts specified.

# Protection Mechanisms / Modules 

The V2 version of this faucet has a modular protection system. 

Even if the name of this project is still "PoW"-Faucet, the PoW protection is a optional part of the faucet just like other modules.

There are various modules available, that can be enabled independendly to fit your protection needs.

## Module: `captcha`

Add captcha protection to fornt page (session start) and/or claim page (session claim)

You need to set a proper `siteKey` / `secret` from [HCaptcha](https://dashboard.hcaptcha.com/sites) or [Google / reCaptcha](https://www.google.com/recaptcha/admin)

```
modules:
  captcha:
    # enable / disable captcha protection
    enabled: true

    # captcha provider
    # hcaptcha:  HCaptcha (https://hcaptcha.com)
    # recaptcha: ReCAPTCHA (https://developers.google.com/recaptcha)
    provider: "hcaptcha"

    # captcha site key
    siteKey: "00000000-0000-0000-0000-000000000000"

    # captcha secret key
    secret: "0xCensoredHCaptchaSecretKey"

    # require captcha to start a new session (default: false)
    checkSessionStart: false

    # require captcha to start claim payout (default: false)
    checkBalanceClaim: false
```

## Module: `concurrency-limit`

Limits the number of concurrent sessions on a per IP / per ETH Address base.

Concurrent sessions are sessions in `running` state. However, sessions leave the `running` state almost immediatly if no module introduces a long running task (eg. mining). So this module is only effective in combination with such a module.

```
modules:
  concurrency-limit:
    # enable / disable concurrency limit
    enabled: true
    
    concurrencyLimit: 1 # only allow 1 concurrent session (sessions in 'running' state at the same time for the same ip / target addr)
    byAddrOnly: false # only check concurrency by target address
    byIPOnly: false # only check concurrency by IP address
    messageByAddr: "" # custom error message when limit is exceeded by same target address
    messageByIP: "" # custom error message when limit is exceeded by same IP address
```

## Module: `ensname`

This module allows entering a mainnet ENS name instead of a wallet address.

By default this is a optional feature. But ENS names can also be made a strict requirement and therefore be used as a protection method via the `required` setting.

```
modules:
  ensname:
    # enable / disable ENS module
    enabled: true
    
    # RPC Host for ENS name resolver (mainnet RPC)
    rpcHost: "https://rpc.flashbots.net/"
    # Custom ENS Resolver contract address
    #ensAddr: "0x"
    
    # require ENS name for sessions
    required: false
```

## Module: `ethinfo`

This module checks the target wallet on the testnet the faucet is running on whenever a session is started.\
There are several restrictions that can be enforced:
* `maxBalance`: Max amount of funds the user is allowed to have in his wallet to be allowed to use the faucet.
* `denyContract`: Deny sessions for contract addresses to avoid farming with forwarder contracts.

```
modules:
  ethinfo:
    # enable / disable max balance protection
    enabled: true

    # check balance and deny session if balance exceeds the limit (in wei)
    maxBalance: 50000000000000000000 # 50 ETH

    # deny sessions for contract addresses
    denyContract: true
```

## Module: `faucet-balance`

This module introduces a global reward factor based on the faucet wallet balance.

It is used to lower the drop amounts when the faucet wallet gets low on funds.

```
modules:
  faucet-balance:
    # enable / disable faucet balance protection
    enabled: true

    # reward restriction based on faucet wallet balance. lowest value applies
    fixedRestriction:
      1000000000000: 90 # 90% if lower than 1000 ETH
      500000000000: 50  # 50% if lower than 500 ETH
      200000000000: 10  # 10% if lower than 200 ETH
      100000000000: 5   # 5% if lower than 100 ETH

    # dynamic reward restriction based on faucet balance
    # alternative to fixedRestriction, if both are set, the lower factor gets applied
    # limits the rewards linearly according to the faucet balance (100% >= targetBalance, 0% <= spareFundsAmount)
    dynamicRestriction:
      targetBalance: 1100000000000000000000 # no restriction with faucet balance > 1100 ETH
```

## Module: `faucet-outflow`
