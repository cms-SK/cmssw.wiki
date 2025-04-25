# CMSSW Fork for Phase 2 ECAL Barrel Spike Killing algorithms development

## Prerequisites

If you want to run the hls algorithms you will need additional external hls code to run
```
git clone https://gitlab.cern.ch/treis/ebswisscross
git clone https://gitlab.cern.ch/treis/ebspiketagger

cd ebswisscross/ && make lib && cd ../
cd ebspiketagger/ && make lib && cd ../
```

help to make CMSSW be aware of those external libraries by creating those files

<details>
<summary>ebhls.xml</summary>

```
<tool name="EbHLS" version="0.1">
  <lib name="EbHLS"/>
  <client>
    <environment name="HLS_BASE" default="/install/path/of/Xilinx/Vitis_HLS/2024.1/"/>
    <environment name="INCLUDE" default="$HLS_BASE/include/"/>
  </client>
</tool>
```
</details>
<details>
<summary>ebspiketagger.xml</summary>

```
<tool name="EbSpikeTaggerHLS" version="0.1">
  <lib name="EbSpikeTaggerHLS"/>
  <client>
    <environment name="HLS_BASE" default="/repo/path/of/ebspiketagger/"/>
    <environment name="LIBDIR" default="$HLS_BASE/lib/"/>
    <environment name="INCLUDE" default="$HLS_BASE/include/"/>
  </client>
</tool> 
```
</details>
<details>
<summary>ebsswisscross.xml</summary>

```
<tool name="EbSwissCrossHLS" version="0.1">
  <lib name="EbSwissCrossHLS"/>
  <client>
    <environment name="HLS_BASE" default="/repo/path/of/ebswisscross/"/>
    <environment name="LIBDIR" default="$HLS_BASE/lib/"/>
    <environment name="INCLUDE" default="$HLS_BASE/include/"/>
  </client>
</tool>
```
</details>

## To check out & run code 

```
cmsrel CMSSW_15_0_0
cd CMSSW_15_0_0/src/
cmsenv 
git cms-checkout-topic -u cms-SK:SK-dev-15_0_0

scram setup ../../ebhls.xml
scram setup ../../ebspiketagger.xml
scram setup ../../ebsswisscross.xml

scram b -j16

# to run thomas reis code
cmsRun SimCalorimetry/EcalEBTrigPrimProducers/test/test_EcalBarrelTPProducer_cfg.py
# to run emulation test
cmsRun SimCalorimetry/EcalEBTrigPrimProducers/test/Demostrator_cfg.py
```

## Contribute

In order to add code please branch off and create pull requests into `SK-dev-15_0_0 

```
git checkout -b <myBranch>

git add <myChanges>
git commit -m 'my commit message'

git remote add origin git@github.com:cms-SK/cmssw.git 
git push origin <myBranch>
```

When `SK-dev-15_0_0_` got updated during branch off and PR please rebase your branch
```
git cms-checkout-topic -u cms-SK:SK-dev-15_0_0
git cms-rebase-topic -u cms-SK:<myBranch>
```
