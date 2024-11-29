# CMSSW Fork for Phase 2 ECAL Barrel Spike Killing algorithms development

## Prerequisites

CMSSW needs additional external hls code to run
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
cmsrel CMSSW_14_2_0_pre4
cd CMSSW_14_2_0_pre4/src/
cmsenv 
git cms-checkout-topic -u cms-SK:SK-dev-14_2_0_pre4

scram setup ../../ebhls.xml
scram setup ../../ebspiketagger.xml
scram setup ../../ebsswisscross.xml

scram b -j16

cmsRun SimCalorimetry/EcalEBTrigPrimProducers/test/test_EcalBarrelTPProducer_cfg.py
```

## Contribute

In order to add code please branch off and create pull requests into `SK-dev-14_2_0_pre4` 

```
git checkout -b <myBranch>

git add <myChanges>
git commit -m 'my commit message'

git remote add origin git@github.com:cms-SK/cmssw.git 
git push origin <myBranch>
```

When `SK-dev-14_2_0_pre4` got updated during branch off and PR please rebase your branch
```
git cms-checkout-topic -u cms-SK:SK-dev-14_2_0_pre4
git cms-rebase-topic -u cms-SK:<myBranch>
```
