# Migration info from v1 to v2

## FindUnits

### Added

* searchAsync()

## RemoteLogin

### Renamed

* Methods
  * connect() -> connectAsync()
  * close() -> closeAsync()

## UnitConnection

### Added

* Methods
  * reconnectAsync()
  * status()
  * chlor.setIntellichlorIsActiveAsync(isActive, senderId)
  * circuit.setCircuitAsync(circuitId, nameIndex, circuitFunction, circuitInterface, freeze, colorPos, senderId)
  * equipment.getCircuitDefinitionsAsync(senderId)
  * equipment.getCircuitNamesAsync(size, senderId)
  * equipment.getCustomNamesAsync(senderId)
  * equipment.setCustomNameAsync(idx, name, senderId)
  * equipment.setEquipmentConfigurationAsync(data, senderId)

* Events
  * intellichlorIsActive
  * circuit
  * circuitDefinitions
  * circuitNames
  * setEquipmentConfiguration
  * setEquipmentConfigurationAck
  * coolSetPointChanged
  * intellibriteDelay
  * getCustomNames
  * setCustomName

### Renamed

* Methods
  * new UnitConnection(server) -> unit = new UnitConnection(), unit.initUnit(server)
  * new UnitConnection(port, address, password) -> unit = new UnitConnection(), unit.init(gatewayName, address, port, password, senderId?)
  * connect() -> connectAsync()
  * close() -> closeAsync()
  * getVersion(senderId) -> getVersionAsync(senderId)
  * pingServer(senderId) -> pingServerAsync(senderId)
  * addClient(clientId, senderId) -> addClientAsync(clientId, senderId)
  * removeClient(clientId, senderId) -> removeClientAsync(clientId, senderId)
  * setHeatMode(controllerId, bodyType, heatMode, senderId) -> body.setHeatModeAsync(bodyId, heatMode, senderId)
  * setSetPoint(controllerId, bodyType, temperature, senderId) -> body.setSetPointAsync(bodyId, temperature, senderId)
  * getChemicalData(senderId) -> chem.getChemicalDataAsync(senderId)
  * getChemHistoryData(fromTime, toTime, senderId) -> chem.getChemHistoryDataAsync(fromTime, toTime, senderId)
  * getSaltCellConfig(senderId) -> chlor.getIntellichlorConfigAsync(senderId)
  * setSaltCellOutput(controllerId, poolOutput, spaOutput, senderId) -> chlor.setIntellichlorOutputAsync(poolOutput, spaOutput, senderId)
  * setCircuitRuntimebyId(circuitId, runTime, senderId) -> circuit.setCircuitRuntimebyIdAsync(circuitId, runTime, senderId)
  * setCircuitState(controllerId, circuitId, circuitState, senderId) -> circuit.setCircuitStateAsync(circuitId, circuitState, senderId)
  * sendLightCommand(controllerId, command, senderId) -> circuit.sendLightCommandAsync(command, senderId)
  * cancelDelay(senderId) -> equipment.cancelDelayAsync(senderId)
  * getControllerConfig(senderId) -> equipment.getControllerConfigAsync(senderId)
  * getEquipmentConfiguration(senderId) -> equipment.getEquipmentConfigurationAsync(senderId)
  * getPoolStatus(senderId) -> equipment.getEquipmentStateAsync(senderid)
  * getHistoryData(fromTime, toTime, senderId) -> equipment.getHistoryDataAsync(fromTime, toTime, senderId)
  * getSystemTime(senderId) -> equipment.getSystemTimeAsync(senderid)
  * setSystemTime(date, adjustForDST, senderId) -> equipment.setSystemTimeAsync(date, adjustForDST, senderid)
  * getWeatherForecast(senderId) -> equipment.getWeatherForecastAsync(senderId)
  * getPumpStatus(pumpId, senderId) -> pump.getPumpStatusAsync(pumpId, senderId)
  * setPumpFlow(pumpId, circuitId, setPoint, isRPMs, senderId) -> pump.setPumpSpeedAsync(pumpId, circuitId, speed, isRPMs, senderId)
  * addNewScheduleEvent(scheduleType, senderId) -> schedule.addNewScheduleEventAsync(scheduleType, senderId)
  * deleteScheduleEventById(scheduleId, senderId) -> schedule.deleteScheduleEventByIdAsync(scheduleId, senderId)
  * getScheduleData(scheduleType, senderId) -> schedule.getScheduleDataAsync(scheduleType, senderId)
  * setScheduleEventById(scheduleId, circuitId, startTime, stopTime, dayMask, flags, heatCmd, heatSetPoint, senderId) -> schedule.setScheduleEventByIdAsync(scheduleId, circuitId, startTime, stopTime, dayMask, flags, heatCmd, heatSetPoint, senderId)

* Events
  * poolStatus -> equipmentState
  * saltCellConfig -> intellichlorConfig
  * setSaltCellConfig -> setIntellichlorConfig
  * setPumpFlow -> setPumpSpeed