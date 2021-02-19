# The Tracker

## Structure (short descriptive code version)

``` php
<?php

namespace Footprint;

use Footprint\Interfaces\IModule;

class Tracker 
{
    /**
     * Internal class variables
     */

    /*
     * internal memory storage, where modules can save/retrieve data
     */
    protected $dataTable = [];

    /*
     * array of loaded modules
     */
    protected $modules = [];

    /*
     * callbacks to be call when a log() is trigger
     */
    protected $logCallbacks = [];

    /*
     * callbacks to be call when a log is being build
     */
    protected $logBuildCallbacks = [];

    /*
     * callbacks to be call when a init() the tracker
     */
    protected $initCallbacks = [];

    /*
     * callbacks to be call when end() the tracker
     */
    protected $endCallbacks = [];
    
    /*
     * value generated with the following form:
     *     date("Y-m-d H:i:s")."_".uniqid();
     * This servers as a key for each entry in the $dataTable variable
     */
    protected $currentLogId = null;

    /*
     * because we have a log id, then we also have log data
     */
    protected $currentLogData = [];

    /**
     * Public Events
     */

    /*
     * method used to add callbacks to be executed when init() is called
     */
    public function onInit(callable $function){}

    /*
     * method used to add callbacks to be executed when end() is called
     */
    public function onEnd(callable $function){}

    /*
     * method used to add callbacks to be executed when log() is called
     */
    public function onLog(callable $function){}

    /*
     * method used to add callbacks to be executed when log() is called
     * Yes when log(), why?, because logging() is composed by 2 steps
     * 1) building the log
     * 2) doing the log
     *
     * So these callbacks are executed while building the log
     */
    public function onLogBuild(callable $function){}
    
    /**
     * Public methods
     */

    /*
     * The following methods are mainly use by th modules loaded into the Tracker
     *
     * addLogData()
     * getLogDataByKey()
     * getLogData()
     * getLogDataAsJSON()
     * getLogId()
     */

    /*
     * when building the "log", this method is use to add data to the log
     * that is being build.
     */
    public function addLogData(string $key, $data){}

    /*
     * when building the log, we can also retrieve some data from it.
     */
    public function getLogDataByKey(string $key){}

    /*
     * retrieves the complete log being build
     */
    public function getLogData(){}

    /*
     * retrieves the complete log being build is JSON format
     */
    public function getLogDataAsJSON(){}

    /*
     * retrieves the ID that identifies he log being build
     */
    public function getLogId(){}

    /*
     * loads a module instance into the Tracker
     */
    public function loadModule(IModule &$module){}

    /*
     * unloads a module identified by a module key, from the Tracker
     */
    public function unloadModule(string $moduleId){}

    /*
     * unloads all modules from the Tracker
     */
    public function unloadAllModules(){}

    /*
     * initialises and ends the Tracker.
     * these methods have to be called right after modules are loaded and right before
     * the tracking is finished respectively.
     */
    public function init(){}
    public function end(){}

    /*
     * main method used by the Tracker in order to build the logs
     */
    public function log(){}

    /**
     * Data handling functions, mainly use by modules.
     * These functions interact with the $dataTable storage.
     * Think about the dataTable as a resource where modules can store data for as logging
     * as the Tracker instance is alive.
     */
    public function deleteData(string $key){}

    public function getData(string $key){}

    public function setData(string $key, string $data){}

    /**
     * Private methods, which are self explanatory I believe.
     */
    private function executeModulesInit(){}

    private function executeModulesEnd(){}

    private function executeModulesLog(){}

    private function executeModulesLogBuild(){}

    private function executeModulesLoad(){}

    private function executeModulesUnLoad(){}
}

```