# micropg_lite changelog
Time format: DD.MM.YYYY
## micropg_lite-V1.0.0 (06.06.2023)
Very first version of micropg_lite which ran on the ESP8266.    

### micropg_lite-V1.1.0 (29.09.2023)
- `CHANGELOG.md` added
- `VERSION` file removed

## micropg_lite-V2.0.0 (29.09.2023)
micropg_lite-V2.0.0 uses way less RAM and enables the users to use more of their own code.

**Changes**:
- Removed a lot of unused variables
- Removed specific errormessages for more efficency
- `LICENSE` file updated (own MIT-Lincense added)
- `README.md` changes
- Removed the `getServerData.py` (is no longer needed)
    - Removed "self.tz_name" variable (was unused)
    - Removed "self.server_version" variable (it didn't have any function)
    - Added random generation for "client_nonce"
- `memory-test.py` script added for testing in the examples/ directory
- `docker-containers-setup.sh` script added in the examples/ directory
- Code formatting
- micropg_lite is now ready to make a pypi package

Thanks to [Betafloof](https://github.com/BetaFloof) for the support ([Pull request](https://github.com/TimonW-Dev/micropg_lite/pull/1))

### micropg_lite-V2.1.0 (29.09.2023)
- README.md updated
- Made everything ready for the pypi.org package

#### micropg_lite-V2.1.1 (11.03.2024)
- Slight changes adopted from nakagami

#### Memory test (12.03.2024, no release)
- Replaced the old memory test by a new one which gives the exact bytes

## micropg_lite-V3.0.0 (04.01.2025)
**micropg_lite V3 has been optimized from scratch and contains almost all the functionalities of micropg. The RAM consumption is currently only slightly higher.**

**Added support for:**
- Escape parameters
- "CREATE DATABASE" and"DROP DATABASE"
- Rollback
- SSL
- ...other features which were not supported in micropg_lite V2

**Lasting restrictions:**
- reduced error handling
- no MD5 auth method support
- No native support for the so-called "executemany" function


**Additional changes:**
- New structure of the wiki ([link](https://github.com/TimonW-Dev/micropg_lite/wiki))
- Improved example files ([directory](https://github.com/TimonW-Dev/micropg_lite/tree/main/examples))
- A new test script has been developed ([directory](https://github.com/TimonW-Dev/micropg_lite/tree/main/development_testfiles))


### micropg_lite-V3.1.0 (25.1.2025)
The release of micropg_lite V3.1 brings a further reduction in memory consumption without any restrictions.

The RAM consumption from micropg_lite V2.1.1 to [micropg_lite V3](https://github.com/TimonW-Dev/micropg_lite/releases/tag/micropg_lite-3.0.0) has slightly increased due to all the features that have been brought back in this release. With the release of micropg_lite V3.1 the RAM consumption is now lower than micropg_lite 2.1.1 without losing any functions

#### micropg_lite-V3.1.1 (25.1.2025)
This version was never published on GitHub, as the files are identical to version 3.1.0. Due to an erroneous upload, the version on [PyPi.org](https://pypi.org/project/micropg-lite/) is now different.

> GitHub version: micropg_lite-3.1.0 <br>
> PyPi version: micropg_lite-3.1.1