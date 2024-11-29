# Fork for Phase 2 ECAL Barrel Spike Killing algorithms development

CMSSW needs additional external libraries, create those files

<details>
<summary>ebhls.xml</summary>

```
<tool name="EbHLS" version="0.1">
  <lib name="EbHLS"/>
  <client>
    <environment name="HLS_BASE" default="/heplnw039/Xilinx/Vitis_HLS/2024.1/"/>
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
    <environment name="HLS_BASE" default="/heplnw039/tschuh/sk/ebspiketagger/"/>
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
    <environment name="HLS_BASE" default="/heplnw039/tschuh/sk/ebswisscross/"/>
    <environment name="LIBDIR" default="$HLS_BASE/lib/"/>
    <environment name="INCLUDE" default="$HLS_BASE/include/"/>
  </client>
</tool>
```
</details>

To check out & run code 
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

In order to contribute please branch off and create pull requests into `SK-dev-14_2_0_pre4` 
```
git remote add origin git@github.com:cms-SK/cmssw.git 
git checkout -b <myBranch>
git add <myChanges>
git commit -m 'my commit message'
git push origin <myBranch>
```

When `SK-dev-14_2_0_pre4` got updated during branch off and PR please rebase your branch
```
git cms-checkout-topic -u cms-SK:SK-dev-14_2_0_pre4
git cms-rebase-topic -u cms-SK:<myBranch>
```
