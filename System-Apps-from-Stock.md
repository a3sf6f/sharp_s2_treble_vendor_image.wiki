# Stock System Apps

Here list all the `/system/app` (SS2/2.080WW) apps that are not found in the AOSP 9.0 nor `/vendor/app` in the stock image. To be checked if it is required to be installed or not.

### Already installed on `/vendor/app`:


```
com.android.nfc  NQNfcNci/NQNfcNci.apk
com.android.stk  Stk/Stk.apk
```

### On stock `/vendor/app` thus leaves it there:

```
com.qapp.secprotect  SecProtect/SecProtect.apk
com.qti.service.colorservice  colorservice/colorservice.apk
com.qualcomm.cabl  CABLService/CABLService.apk
com.qualcomm.qti.poweroffalarm  PowerOffAlarm/PowerOffAlarm.apk
com.qualcomm.qti.qmmi  Qmmi/Qmmi.apk
com.qualcomm.svi  SVIService/SVIService.apk
com.qualcomm.timeservice  TimeService/TimeService.apk
```

### Not installed, to be determined if required or not

```
com.android.facelock  FaceLock/FaceLock.apk
com.android.providers.downloads.ui  DownloadProviderUi/DownloadProviderUi.apk
com.android.providers.partnerbookmarks  PartnerBookmarksProvider/PartnerBookmarksProvider.apk
com.android.providers.userdictionary  UserDictionaryProvider/UserDictionaryProvider.apk

com.dsi.ant.server  AntHalService/AntHalService.apk
com.foxconn.ifaa  TAClient/TAClient.apk

com.qti.confuridialer  ConfURIDialer/ConfURIDialer.apk
com.qti.qualcomm.datastatusnotification  datastatusnotification/datastatusnotification.apk
com.qti.qualcomm.deviceinfo  DeviceInfo/DeviceInfo.apk
com.qti.vzw.ims.internal.tests  com.qti.vzw.ims.internal.tests/com.qti.vzw.ims.internal.tests.apk
com.qti.xdivert  xdivert/xdivert.apk
com.qualcomm.embms  embms/embms.apk
com.qualcomm.qti.accesscache  CarrierCacheService/CarrierCacheService.apk
com.qualcomm.qti.auth.fidocryptoservice  FidoCryptoService/FidoCryptoService.apk
com.qualcomm.qti.auth.sampleauthenticatorservice  SampleAuthenticatorService/SampleAuthenticatorService.apk
com.qualcomm.qti.auth.sampleextauthservice  SampleExtAuthService/SampleExtAuthService.apk
com.qualcomm.qti.auth.secureextauthservice  SecureExtAuthService/SecureExtAuthService.apk
com.qualcomm.qti.auth.securesampleauthservice  SecureSampleAuthService/SecureSampleAuthService.apk
com.qualcomm.qti.callfeaturessetting  CallFeaturesSetting/CallFeaturesSetting.apk
com.qualcomm.qti.confdialer  ConferenceDialer/ConferenceDialer.apk
com.qualcomm.qti.haven.telemetry.service  TelemetryService/TelemetryService.apk
com.qualcomm.qti.ims  imssettings/imssettings.apk
com.qualcomm.qti.loadcarrier  CarrierLoadService/CarrierLoadService.apk
com.qualcomm.qti.qcom_accesslogkit  access-qcom-logkit/access-qcom-logkit.apk
com.qualcomm.qti.qtisystemservice  QtiSystemService/QtiSystemService.apk
com.qualcomm.qti.radioconfiginterface  radioconfig/radioconfig.apk
com.qualcomm.qti.services.secureui  com.qualcomm.qti.services.secureui/com.qualcomm.qti.services.secureui.apk
com.qualcomm.qti.StatsPollManager  StatsPollManager/StatsPollManager.apk
com.qualcomm.qti.telephonyservice  QtiTelephonyService/QtiTelephonyService.apk
com.qualcomm.qti.uceShimService  uceShimService/uceShimService.apk
com.qualcomm.uimremoteclient  uimremoteclient/uimremoteclient.apk
com.qualcomm.uimremoteserver  uimremoteserver/uimremoteserver.apk
com.qualcomm.wfd.service  WfdService/WfdService.apk
com.quicinc.wbcserviceapp  com.quicinc.wbcserviceapp/com.quicinc.wbcserviceapp.apk
com.wapi.wapicertmanage  WapiCertManage/WapiCertManage.apk
org.codeaurora.bluetooth  BluetoothExt/BluetoothExt.apk
org.codeaurora.btmultisim  btmultisim/btmultisim.apk
org.codeaurora.ims  ims/ims.apk
org.simalliance.openmobileapi.service  SmartcardService/SmartcardService.apk
```

### GAPPS, not installed. (for `/vendor/app`) 

```
com.google.android.apps.cloudprint  CloudPrint/CloudPrint.apk
com.google.android.apps.docs  Drive/Drive.apk
com.google.android.apps.maps  Maps/Maps.apk
com.google.android.apps.photos  Photos/Photos.apk
]com.google.android.apps.tachyon  Duo/Duo.apk
com.google.android.ext.shared  GoogleExtShared/GoogleExtShared.apk
com.google.android.gm  Gmail2/Gmail2.apk
com.google.android.marvin.talkback  talkback/talkback.apk
com.google.android.music  Music2/Music2.apk
com.google.android.printservice.recommendation  GooglePrintRecommendationService/GooglePrintRecommendationService.apk
com.google.android.syncadapters.calendar  GoogleCalendarSyncAdapter/GoogleCalendarSyncAdapter.apk
com.google.android.videos  Videos/Videos.apk
com.google.android.webview  WebViewGoogle/WebViewGoogle.apk
com.google.android.youtube  YouTube/YouTube.apk
```

### Considered as bloatware, do not install:

```
com.evenwell.autoregistration  AutoRegistration/AutoRegistration.apk
com.evenwell.dataagent  DataAgent/DataAgent.apk
com.evenwell.DbgCfgTool  DbgCfgTool/DbgCfgTool.apk
com.evenwell.DeviceMonitorControl  DeviceMonitorControl/DeviceMonitorControl.apk
com.evenwell.fqc  FQC/FQC.apk
com.evenwell.healthycare  Healthycare/Healthycare.apk
com.evenwell.pandorasbox.app  PandorasBox/PandorasBox.apk
com.evenwell.pandorasbox  PandorasBoxService/PandorasBoxService.apk
com.evenwell.PowerMonitor  PowerMonitor/PowerMonitor.apk
com.evenwell.pushagent  PushAgentWW/PushAgentWW.apk
com.siui.android.OTAUpdate  OTAUpdate/OTAUpdate.apk
com.siui.defaultapp  DefaultApp/DefaultApp.apk
com.siui.schpwronoff  SchedulePowerOnOff/SchedulePowerOnOff.apk
com.siui.sysapp.applock  AppLock/AppLock.apk
```
