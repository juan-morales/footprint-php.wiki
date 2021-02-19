# The Tracker

## Structure (short descriptive code version)

``` php
<?php

namespace Footprint;

use Footprint\Interfaces\IModule;

class Tracker 
{
    protected $dataTable = [];
    protected $modules = [];

    protected $logCallbacks = [];
    protected $logBuildCallbacks = [];
    protected $initCallbacks = [];
    protected $endCallbacks = [];
    
    protected $currentLogId = null;
    protected $currentLogData = [];

    /**
     * Public Events
     */
    public function onInit(callable $function){}

    public function onEnd(callable $function){}

    public function onLog(callable $function){}

    public function onLogBuild(callable $function){}
    
    /**
     * Public methods
     */
    public function addLogData(string $key, $data){}

    public function getLogDataByKey(string $key){}

    public function getLogData(){}

    public function getLogDataAsJSON(){}

    public function getLogId(){}

    public function init(){}

    public function end(){}

    public function loadModule(IModule &$module){}

    public function unloadModule(string $moduleId){}

    public function unloadAllModules(){}

    public function log(){}

    /**
     * Data handling functions
     */
    public function deleteData(string $key){}

    public function getData(string $key){}

    public function setData(string $key, string $data){}

    /**
     * Private methods
     */
    private function executeModulesInit(){}

    private function executeModulesEnd(){}

    private function executeModulesLog(){}

    private function executeModulesLogBuild(){}

    private function executeModulesLoad(){}

    private function executeModulesUnLoad(){}
}

```