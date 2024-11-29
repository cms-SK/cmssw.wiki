# Fork for Phase 2 ECAL Barrel Spike Killing algorithms development

To check out & run code 
```
cmsrel CMSSW_14_2_0_pre4
cd CMSSW_14_2_0_pre4/src/
cmsenv 
git cms-checkout-topic -u cms-SK:SK-dev-14_2_0_pre4
git remote add origin git@github.com:cms-SK/cmssw.git 

scram b -j16

cmsRun SimCalorimetry/EcalEBTrigPrimProducers/test/test_EcalBarrelTPProducer_cfg.py
```