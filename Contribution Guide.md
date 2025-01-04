We would be very happy if you would help us with improvement ideas for the next version of micropg_lite.

## Developing micropg_lite is not that difficult. 
Here is everything you need:
- microchip with micropyhton
- PostgreSQL database with SSL
- Fork of this repository
- Motivation and time


## micropg_lite.py is developed according to the following specifications:
- No major loss of functions
- Every change must lead to an increase in efficiency
- Backwards compatibility to micropg must be guaranteed. In concrete terms, this means that micropython scripts that work with micropg_lite must also work with micropg. In other words, the function for making database queries must not change.

# Development environment
In addition to the microchip, you need a database. It is recommended to create this with Docker, all you have to do is run the shell script in the [development_testfiles](https://github.com/TimonW-Dev/micropg_lite/tree/main/development_testfiles) folder or build the Docker container manually. The Docker container supports SSL (Which is required in the test_script.py) and automatically imports the database for testing.

For the Docker host, you can either use your local computer, a virtual machine with Linux (e.g. VirtualBox) or WSL.

## How do I check whether my changes lead to an improvement?
Before and after each change to the micropg_lite.py file you can use the [memory_test.py](https://github.com/TimonW-Dev/micropg_lite/blob/main/development_testfiles/memory_test.py). Here you can see immediately whether the RAM consumption has been reduced.

If the RAM consumption has been reduced, you can run [test_script.py](https://github.com/TimonW-Dev/micropg_lite/blob/main/development_testfiles/test_script.py). This then checks whether the most important functions still work and gives an overview at the end. If this script has run successfully, you are welcome to open a pull request so that we can check your changes.

Note: The test script does not check all functions. Therefore, you still have to check yourself whether the changes could have an influence on functions that have not been tested.


> If you have any questions regarding the development, feel free to create an [issue](https://github.com/TimonW-Dev/micropg_lite/issues) on this repository or write me an e-mail to the e-mail address linked in [my profile](https://github.com/TimonW-Dev).