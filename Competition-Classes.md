# Infos
Contains only information about competitor / competition / tournament that are constant during whole season, without any results
## HillInfo
- kPoint [decimal]
- hs [decimal]
- pointsPerMeter [decimal]
- kPointPoints [decimal]
- tailWindPoints [decimal]
- headWindPoints [decimal]
- gatesSpacing [decimal]
- gatePoints [decimal]

## RoundInfo
- roundType [Normal, KO]
- outLimitType [None | Normal | Exact ]
- outLimit [int]
- useOrdRank [List<bool>]
- reversedBibs [bool]
- reassignBibs [bool]

## EventInfo
- name [string]
- hillId [string]
- eventType [Team | Individual]
- qualRankType [None | Event | Classification]
- qualRankId [int]
- inLimitType [None | Normal | Exact ]
- inLimit [int]
- ordRankType [None | Event | Classification]
- ordRankId [int]
- roundInfos [List<RoundInfo>]
- classifications [List<int>]


# Results
# Useful links
[FIS ski jumping xml template for competitions](ftp://ftp.fisski.ch/Software/XML/XMLdescription_JP.pdf)

[FIS competitors csv (from 2019-07-24)](ftp://ftp.fisski.ch/Software/Files/Competitors/Fiscompet_2019-07-24.zip)

