# Viessman-Api
## General
Code as been developed in php7. Git is folowing basic Gitflow principle:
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
The api requires php-curl component to be installed. On raspberry you only need to type in commande line and enter your current user password:
    
    sudo apt-get install php-curl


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
Right now exposed function are auto-generated here: [**Viessmann API**](http://htmlpreview.github.com/?https://github.com/thetrueavatar/Viessmann-Api/blob/develop/docs/namespace-Viessmann.API.html):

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
* getHotWaterStorageTemperature: return hot water storage temperature
* getRoomTemperature: return room temperature

Here are some example. I have done a common file(bootstraph.php) which get credentials from credentials.properties, include phar(içi Viessmann-Api-0.4-SNAPSHOT.phar) and instanciate api:

    <?php
    include 'phar://' . __DIR__ . '/Viessmann-Api-0.4-SNAPSHOT.phar/index.php';

    use Viessmann\API\{ViessmannAPI, ViessmannApiException};

    $credentials = file(__DIR__."/credentials.properties");
    $params = [
        "user" => trim("$credentials[0]", "\n"),
        "pwd" => trim("$credentials[1]", "\n"),
        "deviceId" => "0",
        "circuitId"=>"0"
    ];
    try {
    $viessmannApi = new ViessmannAPI($params);
    } catch (ViessmannApiException $e) {
        echo $e->getMessage();
        exit();
    }

Since 0.3 version you can provide upon instanciation of the ViessmannApi which default deviceId and circuitId should be use for method call. However, this can be overwritten by passing the circuitId as parameter to the method: 

    $viessmannApi->getRoomTemperature(4);// will use circuitId 4.

Basically you have to copy the phar, credentials.properties(filled in with your credentials), bootstrap.php and include the boostrap.php file in your php file.

You cand find a file example/Main.php showing most of the function:

    echo "Température extérieure " . $viessmannApi->getOutsideTemperature() . "\n";
    echo "Température boiler " . $viessmannApi->getBoilerTemperature() . "\n";
    echo "Pente " . $viessmannApi->getSlope() . "\n";
    echo "Parallèle " . $viessmannApi->getShift() . "\n";
    echo "Mode chaudière " . $viessmannApi->getActiveMode() . "\n";
    echo "Programme actif " . $viessmannApi->getActiveProgram() . "\n";
    echo "Is Heating Burner active ? " . $viessmannApi->isHeatingBurnerActive() . "\n";//in php false bool is converted into empty string
    echo "Is Dhw mode active ? " . $viessmannApi->isDhwModeActive() . "\n";
    echo "Température de confort " . $viessmannApi->getComfortProgramTemperature() . "\n";
    echo "Température écho " . $viessmannApi->getEcoProgramTemperature() . "\n";
    echo "Température externe " . $viessmannApi->getExternalProgramTemperature() . "\n";
    echo "Température réduit " . $viessmannApi->getReducedProgramTemperature() . "\n";
    echo "Température supply " . $viessmannApi->getSupplyProgramTemperature() . "\n";
    echo "Est en veille ? " . $viessmannApi->isInStandbyMode() . "\n";
    echo "Température eau chaude " . $viessmannApi->getHotWaterStorageTemperature() . "\n";
    echo "Appelle resources " . $viessmannApi->getRawJsonData(ViessmannFeature::HEATING_CIRCUITS_0_OPERATING_PROGRAMS_ACTIVE) . "\n";
## How to add new feature by yourself:

- Do a fork of my github project. You'll do your update in this fork. Once you have done create a pull request. This request will ask me to merge your change with the main code. I will do a review before merging.
- I'm working on the develop branch. Master is for release.
- The new method have to be added in the ViessmannAPI.php file
- Basically there are 2 case: 
1. your feature has a cifer(ex:heating.circuits.0.circulation.pump
). This means it depends of the circuitId. For this, I'm using kind of code like this:
         
       public function getCirculationPumpStatus($circuitId = NULL)
       {
        return $this->getEntity($this->buildFeature($circuitId, self::CIRCULATION_PUMP))->getProperty("status")["value"];
      }
This buildFeature will take the "heating.circuits", append the current circuitId(can be ovewritten throug param method) and at last add the circulation.pump(it's a constant of ViessmanAPI). This will provide you the heating.circuits.0.circulation.pump string. The getEntity method do the call, and convert the siren/json response into a Siren object. Most of the time, you just have to get the property (here it's status) and ask the value from it.
1. You don't have any cifer then you can just call directly the getEntity method on the feature. I add the feature as constant in ViessmannFeature:

       public function getOutsideTemperature(): string
        {
            return $this->getEntity(ViessmannFeature::HEATING_SENSORS_TEMPERATURE_OUTSIDE)->getProperty("value")["value"];
        }
- To help you to know which value you have to get you can call the getRawJsonData on the feature which will show you the json response. For instance:
    
      <?php
       include __DIR__ . '/bootstrap.php';
       echo $viessmannApi->getRawJsonData(\Viessmann\API\ViessmannFeature::HEATING_SENSORS_TEMPERATURE_OUTSIDE);
   
will give you something like:

            {
      "links": [
        {
          "rel": [
            "self"
          ],
          "href": "https://api.viessmann-platform.io/operational-data/v1/installations/XX/gateways/YYY/devices/0/features/heating.sensors.temperature.outside"
        },
        {
          "rel": [
            "up"
          ],
          "href": "https://api.viessmann-platform.io/operational-data/v1/installations/X/gateways/Y/devices/0/features"
        },
        {
          "rel": [
            "http://schema.viessmann.com/link-relations#live-updates",
            "https://wiki.viessmann.com/display/VPL/Relations#Relations-live-updates"
          ],
          "href": "/operational-data/installations/X/gateways/X/devices/0/features/heating.sensors.temperature.outside"
        }
      ],
      "class": [
        "heating.sensors.temperature.outside",
        "feature"
      ],
      "properties": {
        "status": {
          "type": "string",
          "value": "connected"
        },
        "value": {
          "type": "number",
          "value": **6.5**
        }
      },
      "entities": [
        {
          "rel": [
            "http://schema.viessmann.com/link-relations#feature-meta-information",
            "https://wiki.viessmann.com/display/VPL/Relations#Relations-feature-meta-information",
            "https://wiki.viessmann.com/display/VPL/Amounts#Amounts-unique"
          ],
          "properties": {
            "apiVersion": 1,
            "isEnabled": true,
            "isReady": true,
            "gatewayId": "7571381753685105",
            "feature": "heating.sensors.temperature.outside",
            "uri": "/v1/gateways/7571381753685105/devices/0/features/heating.sensors.temperature.outside",
            "deviceId": "0",
            "timestamp": "2019-11-12T12:21:02.127Z"
          }
        }
      ],
      "actions": []
    } 

The interesting part it the property part which will give you information about what to specify in the getProperty method on the Entity object.
- For setter, it's a little bit more tricky. I usually to a get and have a look at the actions part on the feature will define the format of the data to send. For instance:

      public function setCurve($shift, $slope, $circuitId = NULL)
      {
        $this->setRawJsonData($this->buildFeature($circuitId, self::HEATING_CURVE), "setCurve", "{\"shift\":" . $shift . ",\"slope\":" . $slope . "}");
      }
the "setCurve" and format "{shift:value,slope:value} is coming from the actions part from the get on heating.circuits.0.heating.curve:

    "actions": [
    {
      "method": "POST",
      "isExecutable": true,
      "href": "https://api.viessmann-platform.io/operational-data/v1/installations/55994/gateways/7571381753685105/devices/0/features/heating.circuits.0.heating.curve/setCurve",
      "name": "setCurve",
      "title": "setCurve",
      "fields": [
        {
          "name": "slope",
          "required": true,
          "type": "number",
          "min": 0.2,
          "max": 3.5,
          "stepping": 0.1
        },
        {
          "name": "shift",
          "required": true,
          "type": "number",
          "min": -13,
          "max": 40,
          "stepping": 1
        }
      ],
      "type": "application/json"
    }
  ]

## List of features found in ViCare app that are now as constant in ViessmannFeature.php

    const GATEWAY_BMU = "gateway.bmu";
    const GATEWAY_DEVICES = "gateway.devices";
    const GATEWAY_FIRMWARE = "gateway.firmware";
    const GATEWAY_LOGLEVEL = "gateway.logLevel";
    const GATEWAY = "gateway";
    const GATEWAY_STATUS = "gateway.status";
    const GATEWAY_WIFI = "gateway.wifi";
    const HEATING_BOILER_SENSORS = "heating.boiler.sensors";
    const HEATING_BOILER_SENSORS_TEMPERATURE_COMMONSUPPLY = "heating.boiler.sensors.temperature.commonSupply";
    const HEATING_BOILER_SENSORS_TEMPERATURE_MAIN = "heating.boiler.sensors.temperature.main";
    const HEATING_BOILER_SERIAL = "heating.boiler.serial";
    const HEATING_BOILER = "heating.boiler";
    const HEATING_BOILER_TEMPERATURE = "heating.boiler.temperature";
    const HEATING_BURNER_AUTOMATIC = "heating.burner.automatic";
    const HEATING_BURNER_CURRENT_POWER = "heating.burner.current.power";
    const HEATING_BURNER_MODULATION = "heating.burner.modulation";
    const HEATING_BURNER = "heating.burner";
    const HEATING_BURNER_STATISTICS = "heating.burner.statistics";
    const HEATING_CIRCUITS_0_CIRCULATION_PUMP = "heating.circuits.0.circulation.pump";
    const HEATING_CIRCUITS_0_CIRCULATION_SCHEDULE = "heating.circuits.0.circulation.schedule";
    const HEATING_CIRCUITS_0_CIRCULATION = "heating.circuits.0.circulation";
    const HEATING_CIRCUITS_0_DHW_SCHEDULE = "heating.circuits.0.dhw.schedule";
    const HEATING_CIRCUITS_0_DHW = "heating.circuits.0.dhw";
    const HEATING_CIRCUITS_0_FROSTPROTECTION = "heating.circuits.0.frostprotection";
    const HEATING_CIRCUITS_0_HEATING_CURVE = "heating.circuits.0.heating.curve";
    const HEATING_CIRCUITS_0_HEATING_SCHEDULE = "heating.circuits.0.heating.schedule";
    const HEATING_CIRCUITS_0_HEATING = "heating.circuits.0.heating";
    const HEATING_CIRCUITS_0_OPERATING_MODES_ACTIVE = "heating.circuits.0.operating.modes.active";
    const HEATING_CIRCUITS_0_OPERATING_MODES_DHW = "heating.circuits.0.operating.modes.dhw";
    const HEATING_CIRCUITS_0_OPERATING_MODES_DHWANDHEATING = "heating.circuits.0.operating.modes.dhwAndHeating";
    const HEATING_CIRCUITS_0_OPERATING_MODES_FORCEDNORMAL = "heating.circuits.0.operating.modes.forcedNormal";
    const HEATING_CIRCUITS_0_OPERATING_MODES_FORCEDREDUCED = "heating.circuits.0.operating.modes.forcedReduced";
    const HEATING_CIRCUITS_0_OPERATING_MODES = "heating.circuits.0.operating.modes";
    const HEATING_CIRCUITS_0_OPERATING_MODES_STANDBY = "heating.circuits.0.operating.modes.standby";
    const HEATING_CIRCUITS_0_OPERATING_PROGRAMS_ACTIVE = "heating.circuits.0.operating.programs.active";
    const HEATING_CIRCUITS_0_OPERATING_PROGRAMS_COMFORT = "heating.circuits.0.operating.programs.comfort";
    const HEATING_CIRCUITS_0_OPERATING_PROGRAMS_ECO = "heating.circuits.0.operating.programs.eco";
    const HEATING_CIRCUITS_0_OPERATING_PROGRAMS_EXTERNAL = "heating.circuits.0.operating.programs.external";
    const HEATING_CIRCUITS_0_OPERATING_PROGRAMS_HOLIDAY = "heating.circuits.0.operating.programs.holiday";
    const HEATING_CIRCUITS_0_OPERATING_PROGRAMS_NORMAL = "heating.circuits.0.operating.programs.normal";
    const HEATING_CIRCUITS_0_OPERATING_PROGRAMS_REDUCED = "heating.circuits.0.operating.programs.reduced";
    const HEATING_CIRCUITS_0_OPERATING_PROGRAMS = "heating.circuits.0.operating.programs";
    const HEATING_CIRCUITS_0_OPERATING_PROGRAMS_STANDBY = "heating.circuits.0.operating.programs.standby";
    const HEATING_CIRCUITS_0_OPERATING = "heating.circuits.0.operating";
    const HEATING_CIRCUITS_0_SENSORS = "heating.circuits.0.sensors";
    const HEATING_CIRCUITS_0_SENSORS_TEMPERATURE_ROOM = "heating.circuits.0.sensors.temperature.room";
    const HEATING_CIRCUITS_0_SENSORS_TEMPERATURE = "heating.circuits.0.sensors.temperature";
    const HEATING_CIRCUITS_0_SENSORS_TEMPERATURE_SUPPLY = "heating.circuits.0.sensors.temperature.supply";
    const HEATING_CIRCUITS_0 = "heating.circuits.0";
    const HEATING_CIRCUITS_1_CIRCULATION_PUMP = "heating.circuits.1.circulation.pump";
    const HEATING_CIRCUITS_1_CIRCULATION_SCHEDULE = "heating.circuits.1.circulation.schedule";
    const HEATING_CIRCUITS_1_CIRCULATION = "heating.circuits.1.circulation";
    const HEATING_CIRCUITS_1_DHW_SCHEDULE = "heating.circuits.1.dhw.schedule";
    const HEATING_CIRCUITS_1_DHW = "heating.circuits.1.dhw";
    const HEATING_CIRCUITS_1_FROSTPROTECTION = "heating.circuits.1.frostprotection";
    const HEATING_CIRCUITS_1_HEATING_CURVE = "heating.circuits.1.heating.curve";
    const HEATING_CIRCUITS_1_HEATING_SCHEDULE = "heating.circuits.1.heating.schedule";
    const HEATING_CIRCUITS_1_HEATING = "heating.circuits.1.heating";
    const HEATING_CIRCUITS_1_OPERATING_MODES_ACTIVE = "heating.circuits.1.operating.modes.active";
    const HEATING_CIRCUITS_1_OPERATING_MODES_DHW = "heating.circuits.1.operating.modes.dhw";
    const HEATING_CIRCUITS_1_OPERATING_MODES_DHWANDHEATING = "heating.circuits.1.operating.modes.dhwAndHeating";
    const HEATING_CIRCUITS_1_OPERATING_MODES_FORCEDNORMAL = "heating.circuits.1.operating.modes.forcedNormal";
    const HEATING_CIRCUITS_1_OPERATING_MODES_FORCEDREDUCED = "heating.circuits.1.operating.modes.forcedReduced";
    const HEATING_CIRCUITS_1_OPERATING_MODES = "heating.circuits.1.operating.modes";
    const HEATING_CIRCUITS_1_OPERATING_MODES_STANDBY = "heating.circuits.1.operating.modes.standby";
    const HEATING_CIRCUITS_1_OPERATING_PROGRAMS_ACTIVE = "heating.circuits.1.operating.programs.active";
    const HEATING_CIRCUITS_1_OPERATING_PROGRAMS_COMFORT = "heating.circuits.1.operating.programs.comfort";
    const HEATING_CIRCUITS_1_OPERATING_PROGRAMS_ECO = "heating.circuits.1.operating.programs.eco";
    const HEATING_CIRCUITS_1_OPERATING_PROGRAMS_EXTERNAL = "heating.circuits.1.operating.programs.external";
    const HEATING_CIRCUITS_1_OPERATING_PROGRAMS_HOLIDAY = "heating.circuits.1.operating.programs.holiday";
    const HEATING_CIRCUITS_1_OPERATING_PROGRAMS_NORMAL = "heating.circuits.1.operating.programs.normal";
    const HEATING_CIRCUITS_1_OPERATING_PROGRAMS_REDUCED = "heating.circuits.1.operating.programs.reduced";
    const HEATING_CIRCUITS_1_OPERATING_PROGRAMS = "heating.circuits.1.operating.programs";
    const HEATING_CIRCUITS_1_OPERATING_PROGRAMS_STANDBY = "heating.circuits.1.operating.programs.standby";
    const HEATING_CIRCUITS_1_OPERATING = "heating.circuits.1.operating";
    const HEATING_CIRCUITS_1_SENSORS = "heating.circuits.1.sensors";
    const HEATING_CIRCUITS_1_SENSORS_TEMPERATURE_ROOM = "heating.circuits.1.sensors.temperature.room";
    const HEATING_CIRCUITS_1_SENSORS_TEMPERATURE = "heating.circuits.1.sensors.temperature";
    const HEATING_CIRCUITS_1_SENSORS_TEMPERATURE_SUPPLY = "heating.circuits.1.sensors.temperature.supply";
    const HEATING_CIRCUITS_1 = "heating.circuits.1";
    const HEATING_CIRCUITS = "heating.circuits";
    const HEATING_CONTROLLER_SERIAL = "heating.controller.serial";
    const HEATING_DEVICE = "heating.device";
    const HEATING_DEVICE_TIME_OFFSET = "heating.device.time.offset";
    const HEATING_DEVICE_TIME = "heating.device.time";
    const HEATING_DHW_CHARGING_LEVEL = "heating.dhw.charging.level";
    const HEATING_DHW_CHARGING = "heating.dhw.charging";
    const HEATING_DHW_ONETIMECHARGE = "heating.dhw.oneTimeCharge";
    const HEATING_DHW_PUMPS_CIRCULATION = "heating.dhw.pumps.circulation";
    const HEATING_DHW_PUMPS_PRIMARY = "heating.dhw.pumps.primary";
    const HEATING_DHW_SCHEDULE = "heating.dhw.schedule";
    const HEATING_DHW_SENSORS = "heating.dhw.sensors";
    const HEATING_DHW_SENSORS_TEMPERATURE_HOTWATERSTORAGE = "heating.dhw.sensors.temperature.hotWaterStorage";
    const HEATING_DHW_SENSORS_TEMPERATURE_OUTLET = "heating.dhw.sensors.temperature.outlet";
    const HEATING_DHW = "heating.dhw";
    const HEATING_DHW_TEMPERATURE = "heating.dhw.temperature";
    const HEATING_ERRORS_ACTIVE = "heating.errors.active";
    const HEATING_ERRORS_HISTORY = "heating.errors.history";
    const HEATING_ERRORS = "heating.errors";
    const HEATING_GAS_CONSUMPTION_DHW = "heating.gas.consumption.dhw";
    const HEATING_GAS_CONSUMPTION_HEATING = "heating.gas.consumption.heating";
    const HEATING_SENSORS = "heating.sensors";
    const HEATING_SENSORS_TEMPERATURE_OUTSIDE = "heating.sensors.temperature.outside";
    const HEATING_SENSORS_TEMPERATURE = "heating.sensors.temperature";
    const HEATING_SERVICE = "heating.service";
    const HEATING = "heating";