Direct connect response to status command:

{
  r: {
    indoorUnit: {
      status: {
        activeThermistor: 'unset',
        defrost: false,
        fanSpeed: 'superQuiet',
        filterDirty: false,
        hotAdjust: false,
        mode: 'off',
        roomTemp: 24.5,
        runTest: 0,
        spCool: 23,
        spHeat: 20,
        standby: false,
        tempSource: 'unset',
        vaneDir: 'auto'
      }
    }
  }
}


Note:

pykumo has commands to query capabilities of device

query = '{"c":{"sensors":{}}}'.encode('utf-8')

query = '{"c":{"adapter":{"status":{}}}}'.encode('utf-8')
