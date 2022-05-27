
+ [x] [zCVob](#zCVob)
    + [x] [zCVobLevelCompo](#zCVobLevelCompo)
    + [x] [oCItem](#oCItem)
    + [x] [oCMOB](#oCMOB)
        + [x] [oCMobInter](#oCMobInter)
            + [x] [oCMobBed](#oCMobBed)
            + [x] [oCMobFire](#oCMobFire)
            + [ ] [oCMobLadder](#oCMobLadder)
            + [x] [oCMobSwitch](#oCMobSwitch)
            + [ ] [oCMobWheel](#oCMobWheel)
            + [x] [oCMobContainer](#oCMobContainer)
            + [x] [oCMobDoor](#oCMobDoor)
    + [x] [zCPFXControler](#zCPFXControler)
    + [ ] [zCVobAnimate](#zCVobAnimate)
    + [ ] [zCVobLensFlare](#zCVobLensFlare)
    + [x] [zCVobLight](#zCVobLight)
    + [x] [zCVobSpot](#zCVobSpot)
    + [x] [zCVobStartpoint](#zCVobStartpoint)
    + [x] [zCVobSound](#zCVobSound)
        + [x] [zCVobSoundDaytime](#zCVobSoundDaytime)
    + [x] [oCZoneMusic](#oCZoneMusic)
        + [x] [oCZoneMusicDefault](#oCZoneMusicDefault)
    + [ ] [zCZoneZFog](#zCZoneZFog)
        + [ ] [zCZoneZFogDefault](#zCZoneZFogDefault)
    + [ ] [zCZoneVobFarPlane](#zCZoneVobFarPlane)
        + [ ] [zCZoneVobFarPlaneDefault](#zCZoneVobFarPlaneDefault)
    + [x] [zCCodeMaster](#zCCodeMaster)
    + [x] [zCTrigger](#zCTrigger)
        + [x] [zCMover](#zCMover)
        + [x] [oCTriggerScript](#oCTriggerScript)
        + [x] [zCTriggerList](#zCTriggerList)
        + [x] [oCTriggerChangeLevel](#oCTriggerChangeLevel)
        + [x] [zCTriggerWorldStart](#zCTriggerWorldStart)
    + [x] [zCMessageFilter](#zCMessageFilter)
    + [x] [zCTouchDamage](#zCTouchDamage)
        + [x] [oCTouchDamage](#oCTouchDamage)
    + [x] [zCTriggerUntouch](#zCTriggerUntouch)
    + [ ] [zCCSCamera](#zCCSCamera)
    + [ ] [zCEarthquake](#zCEarthquake)

#### zCVob
```c++
struct zCVob {
    string presetName;
    bBox   bbox3DWS;
    zMat3  trafoOSToWSRot;
    zVec3  trafoOSToWSPos;
    string vobName;
    string visual;
    bool   showVisual;
    enum   visualCamAlign;
    #if GOTHIC1  
    bool  cdStatic;
    bool  cdDyn;
    bool  staticVob;
    enum  dynamicShadow;
    #endif
    enum   visualAniMode;
    #if GOTHIC2  
    float  visualAniModeStrength;
    float  vobFarClipZScale;
    bool   cdStatic;
    bool   cdDyn;
    bool   staticVob;
    bool   dynamicShadow;
    float  zBias;
    bool   isAmbient;
    #endif
    };
```
#### zCVobLevelCompo
```c++
struct zCVobLevelCompo : zCVob {};
```
#### oCItem
```c++
struct oCItem : zCVob {
    instance itemInstance;
    };
```
#### oCMOB
```c++
struct oCMOB : zCVob {
    string focusName;
    int    hitpoints;
    int    damage;
    bool   moveable;
    bool   takeable;
    bool   focusOverride;
    enum   soundMaterial;
    string visualDestroyed;
    string owner;
    string ownerGuild;
    bool   isDestroyed;
    };
```

#### oCMobInter
```c++
struct oCMobInter : oCMOB {
    int    stateNum;
    string triggerTarget;
    string useWithItem;
    string conditionFunc;
    string onStateFunc;
    bool   rewind;
    };
```

#### oCMobBed
```c++
struct oCMobBed : oCMobInter {};
```

#### oCMobFire
```c++
// Not implemented
struct oCMobFire : oCMobInter {
    string fireSlot;
    string fireVobtreeName;
    };
```

#### oCMobLadder
```c++
// Not implemented
struct oCMobLadder : oCMobInter {};
```

#### oCMobSwitch
```c++
struct oCMobSwitch : oCMobInter {};
```

#### oCMobWheel
```c++
// Not implemented
struct oCMobWheel : oCMobInter {};
```

#### oCMobDoor
```c++
struct oCMobDoor : oCMobInter {
    bool locked;
    string keyInstance;
    string pickLockStr;
    };
```

#### zCPFXControler
```c++
struct zCPFXControler : zCVob {
    string pfxName;
    bool   killVobWhenDone;
    bool   pfxStartOn;
    };
```

#### zCVobAnimate
```c++
struct zCVobAnimate : zCVob {
    bool startOn;
    };
```

#### zCVobLensFlare
```c++
struct zCVobLensFlare : zCVob {
    string lensflareFX;
    };
```

#### zCVobLight
```c++
struct zCVobLight : zCVob {
    string lightPresetInUse;
    enum   lightType;
    float  range;
    color  color;
    float  spotConeAngle;
    bool   lightStatic;
    enum   lightQuality;
    string lensflareFX;
#if (lightStatic == true)
       bool   turnedOn;
       string rangeAniScale;
       float  rangeAniFPS;
       bool   rangeAniSmooth;
       string colorAniList;
       float  colorAniFPS;
       bool   colorAniSmooth;
#  if GOTHIC2
       bool   canMove;
#  endif
#endif
    };
```

#### zCVobSpot
```c++
struct zCVobSpot : zCVob {};
```

#### zCVobStartpoint
```c++
struct zCVobStartpoint : zCVob {};
```

#### zCVobSound
```c++
struct zCVobSound : zCVob {
    float  sndVolume;
    enum   sndMode;
    float  sndRandDelay;
    float  sndRandDelayVar;
    bool   sndStartOn;
    bool   sndAmbient3D;
    bool   sndObstruction;
    float  sndConeAngle;
    enum   sndVolType;
    float  sndRadius;
    string sndName;
    };
```

#### zCVobSoundDaytime
```c++
struct zCVobSoundDaytime : zCVobSound {
    float  sndStartTime;
    float  sndEndTime;
    string sndName2;
    };
```

#### oCZoneMusic
```c++
struct oCZoneMusic : zCVob {
    bool  enabled;
    int   priority;
    bool  ellipsoid;
    float reverbLevel;
    float volumeLevel;
    bool  loop;
    };
```

#### oCZoneMusicDefault
```c++
struct oCZoneMusicDefault : oCZoneMusic {};
```

#### zCZoneZFog
```c++
struct zCZoneZFog : zCVob {
    float fogRangeCenter;
    float innerRangePerc;
    color fogColor;
#if GOTHIC2
    bool fadeOutSky;
    bool overrideColor;
#endif
    };
```

#### zCZoneZFogDefault
```c++
struct zCZoneZFogDefault : zCZoneZFog {};
```

#### zCZoneVobFarPlane
```c++
struct zCZoneVobFarPlane : zCVob {
    float vobFarPlaneZ;
    float innerRangePerc;
    };
```

#### zCZoneVobFarPlane
```c++
struct zCZoneVobFarPlaneDefault : zCZoneVobFarPlane {};
```

#### zCCodeMaster
```c++
// Partial implementation: no order
struct zCCodeMaster : zCVob {
    string   triggerTarget;
    bool     orderRelevant;
    bool     firstFalseIsFailure;
    string   triggerTargetFailure;
    bool     untriggeredCancels;
    string[] slaveVobName;
    };
```

#### zCTrigger
```c++
struct zCTrigger : zCVob {
    string  triggerTarget;
    uint8_t flags;
    uint8_t filterFlags;
    string  respondToVobName;
    int     numCanBeActivated;
    float   retriggerWaitSec;
    float   damageThreshold;
    float   fireDelaySec;
    };
```

#### oCCSTrigger
```c++
using oCCSTrigger = zCTrigger;
```

#### zCMover
```c++
struct zKeyFrame final {
    float3 pos={};
    float4 rotation={};  // Quaternion
    };
// Partial implementation: no animation
struct zCMover : zCTrigger {
    enum        moverBehavior;
    float       touchBlockerDamage;
    float       stayOpenTimeSec;
    bool        moverLocked;
    bool        autoLinkEnabled;
#if GOTHIC2
    bool        autoRotate;
#endif    
    uint16_t    numKeyframes;
#if numKeyframes>0
    float       moveSpeed;
    enum        posLerpType;
    enum        speedType;
    zKeyFrame[] keyframes;
#endif
    string      sfxOpenStart;
    string      sfxOpenEnd;
    string      sfxMoving;
    string      sfxCloseStart;
    string      sfxCloseEnd;
    string      sfxLock;
    string      sfxUnlock;
    string      sfxUseLocked;
    };
```
#### zCMoverControler
```c++
struct zCMoverControler : zCVob {
    string triggerTarget;
#if GOTHIC1
   enum moverMessage;
#else
   byte moverMessage;
#endif
    int gotoFixedKey;
    };
```
    
#### oCTriggerScript
```c++
struct oCTriggerScript : zCTrigger {
    string scriptFunc;
    };
```

#### zCTriggerList
```c++
struct zCTriggerList::Entry final {
#if GOTHIC2
    string triggerTarget{id};
#else
    string slaveVobName{id};
#endif
    float  fireDelay{id};
    };

struct zCTriggerList : zCTrigger {
    int32   listProcess;
    Entry[] list;
    };
```

#### oCTriggerChangeLevel
```c++
struct oCTriggerChangeLevel : zCTrigger {
    string levelName;
    string startVobName;
    };
```

#### zCTriggerWorldStart
```c++
struct zCTriggerWorldStart : zCTrigger {
    string triggerTarget;
    bool   fireOnlyFirstTime;
    };
```

#### zCMessageFilter
```c++
struct zCMessageFilter : zCVob {
    string triggerTarget;
    enum   onTrigger;
    enum   onUntrigger;
    };
```

#### zCTouchDamage
```c++
struct zCTouchDamage : zCVob {
    float damage;
    bool  Barrier;
    bool  Blunt;
    bool  Edge;
    bool  Fire;
    bool  Fly;
    bool  Magic;
    bool  Point;
    bool  Fall;
    float damageRepeatDelaySec;
    float damageVolDownScale;
    enum  damageCollType;
    };
```

#### oCTouchDamage
```c++
struct oCTouchDamage : zCTouchDamage {};
```

#### zCTriggerUntouch
```c++
struct zCTriggerUntouch : zCVob {
    string triggerTarget;
    };
```

#### zCCSCamera
```c++
struct zCCamTrj_KeyFrame : zCVob {
    float time;
    float angleRollDeg
    float camFOVScale
    enum  motionType
    enum  motionTypeFOV
    enum  motionTypeRoll
    enum  motionTypeTimeScale
    float tension
    float bias
    float continuity
    float timeScale
    bool  timeIsFixed
    zMAT4 originalPose;
    };
    
struct zCCSCamera : zCVob {
    zCCamTrj_KeyFrame[] frames = this->zCVob::childVobs;
    enum   camTrjFOR;
    enum   targetTrjFOR;
    enum   loopMode;
    enum   splLerpMode;
    bool   ignoreFORVobRotCam;
    bool   ignoreFORVobRotTarget;
    bool   adaptToSurroundings;
    bool   easeToFirstKey;
    bool   easeFromLastKey;
    float  totalTime;
    string autoCamFocusVobName;
    bool   autoCamPlayerMovable;
    bool   autoCamUntriggerOnLastKey;
    float  autoCamUntriggerOnLastKeyDelay;
    int    numPos;
    int    numTargets;
    };
```

#### zCEarthquake
```c++
struct zCEarthquake : zCVob {
    float radius;
    float timeSec;
    zVEC3 amplitudeCM;
    };
```

