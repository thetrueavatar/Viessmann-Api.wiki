# Viessman-Api
## General
Code as been develop in php7. Git is folowing basic Gitflow principle:
- Master branch contains release(0.1,0.2,0.3,...)
- Develop branch contains developpment(feature) finalized. Version will be SNAPHOST suffixed
- Feature/xxx branch will contains not yet finished development. 

Dependency managment is done through composer.
Oauth client is implemented with PHPAuthLib library:  https://github.com/Lusitanian/PHPoAuthLib
Siren Json parsing is done with siren-php https://github.com/tomphp/siren-php

**The API is release as on signle phar file which can be directly included in a php file**

## How to compile phar:
A shell script is avaiable on script/createPhar.sh
it run this command in the root of the git
`php -d phar.readonly=0 phar-builder.phar package composer.json` .
phar-builder.phar parameters are configure in the composer.json:

    "extra": {
        "phar-builder": {
            "compression": "GZip",
            "name": "Viessmann-Api-0.2.phar",
            "output-dir": "./example",
            "entry-point": "./index.php",
            "include": "php",
            "include-dev": false,
            "skip-shebang":false
        }
    }
Once the script is launched, it will create a new version of the phar in the example directory.
## Run
example/Main.php is a single file that show most of the available function:

The main point on how to use the api si to include the phar through
_include 'phar://../bin/Viessmann-Api-0.1-SNAPSHOT.phar/index.php'_ . This include the whole api and auto-load every class.

To use the api, you only have to instanciate the ViessmannApi class with an array of parameter
* user: username viessmann
* pwd: password viessmann
* uri: callback url after Oauth2. Not sure it's usefull and might be removed in the furter release.

All together 

    <?php
    include 'phar://'.__DIR__.'/Viessmann-Api-0.3-SNAPSHOT.phar/index.php';
    use Viessmann\API\ViessmannAPI;
    $params = [
        "user" => "username",
        "pwd" => "password",
        "uri" => "vicare://oauth-callback/everest"
    ];
    $viessmannApi = new ViessmannAPI($params);

### Available function:

getFeatures() get a huge json file containing all the feature provide by the service.

getRawJsonData return json/siren corresponding to the given feature
setRawJsonData allow you to change data of a feature. You have to pass 3 argument:
feature,
action,
json containing the data to update.
I have added some constant for the main feature(see botom page).

I have implemented some simplified method to ease use:
* getInstallationId: return installation id
* getGatewayId: return gateway id
* getFeatures: return all the feature in json format
* getOutsideTemperature: return outside temperature
* getBoilerTemperature: return Boiler temperature
* getSlope: return the slope of the curve
* getShift: return the shift of the curve
* getActiveMode: return active mode(hotwater only, ...)
* getActiveProgram: return active program(normal, reduced,...)
* isHeatingBurnerActive: return true is heatingBurner is active
* isDhwModeActive: return true/false DHW is active
* getComfortProgramTemperature: return comfort program temperature configured
* getEchoProgramTemperature: return echo program temperature configured
* getExternalProgramTemperature: return external program temperature configured
* getNormalProgramTemperature: return normal program temperature configured
* getReducedProgramTemperature: return reduced program temperature configured
* getSupplyProgramTemperature: return supply program temperature configured
* isInStandbyMode:  return  true if in standbymode
* setDhwTemperature : define new temperature for ECS

Here are some example. I have done a common file(bootstraph.php) which get credentials from credentials.properties, include phar(içi Viessmann-Api-0.3-SNAPSHOT.phar) and instanciate api:

    <?php
    include 'phar://'.__DIR__.'/Viessmann-Api-0.3-SNAPSHOT.phar/index.php';
    use Viessmann\API\ViessmannAPI;
    $credentials = file(__DIR__."/credentials.properties");
    $params = [
        "user" => trim("$credentials[0]", "\n"),
        "pwd" => trim("$credentials[1]", "\n"),
        "uri" => "vicare://oauth-callback/everest"
    ];
    $viessmannApi = new ViessmannAPI($params);

Basically you have to copy the phar, credentials.properties(filled in with your credentials), bootstrap.php and include the boostrap.php file in your php file.

You cand find a file example/Main.php showing most of the function:

    <?php
    include __DIR__.'/bootstrap.php';
    echo $viessmannApi->getFeatures();
    echo "Température extérieure " . $viessmannApi->getOutsideTemperature() . "\n";
    echo "Température boiler " . $viessmannApi->getBoilerTemperature() . "\n";
    echo "Pente " . $viessmannApi->getSlope() . "\n";
    echo "Parallèle " . $viessmannApi->getShift() . "\n";
    echo "Mode chaudière " . $viessmannApi->getActiveMode() . "\n";
    echo "Programme actif " . $viessmannApi->getActiveProgram() . "\n";
    echo "Is Heating Burner active ? " . $viessmannApi->isHeatingBurnerActive() . "\n";//in php false bool is converted into empty string
    echo "Is Dhw mode active ? " . $viessmannApi->isDhwModeActive() . "\n";
    echo "Température de confort " . $viessmannApi->getComfortProgramTemperature() . "\n";
    echo "Température écho " . $viessmannApi->getEchoProgramTemperature() . "\n";
    echo "Température externe " . $viessmannApi->getExternalProgramTemperature() . "\n";
    echo "Température réduit " . $viessmannApi->getReducedProgramTemperature() . "\n";
    echo "Température supply " . $viessmannApi->getSupplyProgramTemperature() . "\n";
    echo "Est en veille ? " . $viessmannApi->isInStandbyMode() . "\n";
    echo "Appelle resources " . $viessmannApi->getRawJsonData(ViessmannAPI::HEATING_PROGRAM_ACTIVE). "\n";
    #echo "écriture température ecs avec json ".$viessmanApi->setRawJsonData(ViessmannAPI::HEATING_DWH_TEMPERATURE,"setTargetTemperature","{\"temperature\":60.0}"). "\n";
    #echo "écriture température ecs ".$viessmanApi->setDhwTemperature("58.0"). "\n";

Constant available in Viessmann-API.php

    const BOILER_TEMP="heating.boiler.sensors.temperature.main";
    const HEATING_BURNER="heating.burner";
    const HEATING_CIRCUITS="heating.circuits";
    const HEATING_CIRCUITS_0="heating.circuits.0";
    const HEATING_CURVE="heating.circuits.0.heating.curve";
    const HEATING_OPERATING_MODES="heating.circuits.0.operating.modes.active";
    const HEATING_DWH_MODE="heating.circuits.0.operating.modes.dhw";
    const HEATING_DWH_AND_HEATING_MODE="heating.circuits.0.operating.modes.dhwAndHeating";
    const HEATING_FORCED_NORMAL_MODE="heating.circuits.0.operating.modes.forcedNormal";
    const HEATING_FORCED_REDUCTED_MODE="heating.circuits.0.operating.modes.forcedReduced";
    const HEATING_STANDY_MODE="heating.circuits.0.operating.modes.standby";
    const HEATING_PROGRAM_ACTIVE="heating.circuits.0.operating.programs.active";
    const HEATING_PROGRAM_COMFORT="heating.circuits.0.operating.programs.comfort";
    const HEATING_PROGRAM_ECHO="heating.circuits.0.operating.programs.eco";
    const HEATING_PROGRAM_EXTERNAL="heating.circuits.0.operating.programs.external";
    const HEATING_PROGRAM_NORMAL="heating.circuits.0.operating.programs.normal";
    const HEATING_PROGRAM_REDUCED="heating.circuits.0.operating.programs.reduced";
    const HEATING_PROGRAM_STANDBY="heating.circuits.0.operating.programs.standby";
    const HEATING_PROGRAM_SUPLY="heating.circuits.0.sensors.temperature.supply";
    const HEATING_TIME_OFFSET="heating.device.time.offset";
    const HEATING_DWH="heating.dhw";
    const HEATING_CIRCUITS_1_DHW="heating.circuits.1.dhw";
    const HEATING_DWH_TEMPERATURE="heating.dhw.temperature";
    const HEATING_DWH_SENSORS="heating.dhw.sensors";
    const HEATING_DWH_SENSORS_TEMPERATURE="heating.dhw.sensors.temperature";
    const HEATING_DWH_SCHEDULE="heating.dhw.schedule";
    const HEATING_DWH_TEMPERATURE_HOTWATER_STORAGE="heating.dhw.sensors.temperature.hotWaterStorage";
    const HEATING_DWH_TEMPERATURE_OUTLET="heating.dhw.sensors.temperature.outlet";
    const HEATING_GAS_CONSUMPTION_DHW="heating.gas.consumption.dhw";
    const HEATING_TEMP_OUTSIDE="heating.sensors.temperature.outside";
    const HEATING_SENSORS_TEMPERATURE="heating.sensors.temperature";
    const HEATING_TIMEBASE="heating.service.timeBased";
    const HEATING_SENSORS="heating.sensors";
    const GATEWAY_DEVICES="gateway.devices";

List of features found in ViCare app:

Liste des features trouvées dans l'application ViCare:

        gateway.bmu
        gateway.devices
        gateway.firmware
        gateway.logLevel
        gateway
        gateway.status
        gateway.wifi
        heating.boiler.sensors
        heating.boiler.sensors.temperature.commonSupply
        heating.boiler.sensors.temperature.main
        heating.boiler.serial
        heating.boiler
        heating.boiler.temperature
        heating.burner.automatic
        heating.burner.current.power
        heating.burner.modulation
        heating.burner
        heating.burner.statistics
        heating.circuits.0.circulation.pump
        heating.circuits.0.circulation.schedule
        heating.circuits.0.circulation
        heating.circuits.0.dhw.schedule
        heating.circuits.0.dhw
        heating.circuits.0.frostprotection
        heating.circuits.0.heating.curve
        heating.circuits.0.heating.schedule
        heating.circuits.0.heating
        heating.circuits.0.operating.modes.active
        heating.circuits.0.operating.modes.dhw
        heating.circuits.0.operating.modes.dhwAndHeating
        heating.circuits.0.operating.modes.forcedNormal
        heating.circuits.0.operating.modes.forcedReduced
        heating.circuits.0.operating.modes
        heating.circuits.0.operating.modes.standby
        heating.circuits.0.operating.programs.active
        heating.circuits.0.operating.programs.comfort
        heating.circuits.0.operating.programs.eco
        heating.circuits.0.operating.programs.external
        heating.circuits.0.operating.programs.holiday
        heating.circuits.0.operating.programs.normal
        heating.circuits.0.operating.programs.reduced
        heating.circuits.0.operating.programs
        heating.circuits.0.operating.programs.standby
        heating.circuits.0.operating
        heating.circuits.0.sensors
        heating.circuits.0.sensors.temperature.room
        heating.circuits.0.sensors.temperature
        heating.circuits.0.sensors.temperature.supply
        heating.circuits.0
        heating.circuits.1.circulation.pump
        heating.circuits.1.circulation.schedule
        heating.circuits.1.circulation
        heating.circuits.1.dhw.schedule
        heating.circuits.1.dhw
        heating.circuits.1.frostprotection
        heating.circuits.1.heating.curve
        heating.circuits.1.heating.schedule
        heating.circuits.1.heating
        heating.circuits.1.operating.modes.active
        heating.circuits.1.operating.modes.dhw
        heating.circuits.1.operating.modes.dhwAndHeating
        heating.circuits.1.operating.modes.forcedNormal
        heating.circuits.1.operating.modes.forcedReduced
        heating.circuits.1.operating.modes
        heating.circuits.1.operating.modes.standby
        heating.circuits.1.operating.programs.active
        heating.circuits.1.operating.programs.comfort
        heating.circuits.1.operating.programs.eco
        heating.circuits.1.operating.programs.external
        heating.circuits.1.operating.programs.holiday
        heating.circuits.1.operating.programs.normal
        heating.circuits.1.operating.programs.reduced
        heating.circuits.1.operating.programs
        heating.circuits.1.operating.programs.standby
        heating.circuits.1.operating
        heating.circuits.1.sensors
        heating.circuits.1.sensors.temperature.room
        heating.circuits.1.sensors.temperature
        heating.circuits.1.sensors.temperature.supply
        heating.circuits.1
        heating.circuits
        heating.controller.serial
        heating.device
        heating.device.time.offset
        heating.device.time
        heating.dhw.charging.level
        heating.dhw.charging
        heating.dhw.oneTimeCharge
        heating.dhw.pumps.circulation
        heating.dhw.pumps.primary
        heating.dhw.schedule
        heating.dhw.sensors
        heating.dhw.sensors.temperature.hotWaterStorage
        heating.dhw.sensors.temperature.outlet
        heating.dhw
        heating.dhw.temperature
        heating.errors.active
        heating.errors.history
        heating.errors
        heating.gas.consumption.dhw
        heating.gas.consumption.heating
        heating.sensors
        heating.sensors.temperature.outside
        heating.sensors.temperature
        heating.service
        heating