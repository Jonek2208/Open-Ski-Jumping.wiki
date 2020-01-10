# Infos
Contains only information about competitor / competition / tournament that are constant during whole season, without any results
## HillInfo
- kPoint
- hs
- pointsPerMeter
- kPointPoints
- tailWindPoints
- headWindPoints
- gatesSpacing
- gatePoints

DistancePoints = kPointPoints + (distance - kPoint) * pointsPerMeter

## EventInfo
- name
- hillId
- eventType {Team | Individual}
- qualRankType {None | Event | Classification}
- qualRankId
- useQualRank (adds qualRank points to event points)
- inLimitType {None | Normal (ex-aequo on last places) | Exact (no ex-aequo on last places)}
- inLimit
- ordRankType {None | Event | Classification}
- ordRankId
- roundInfos
- classifications


# Results
# Useful links
[FIS ski jumping xml template for competitions](ftp://ftp.fisski.ch/Software/XML/XMLdescription_JP.pdf)

[FIS competitors csv (from 2019-07-24)](ftp://ftp.fisski.ch/Software/Files/Competitors/Fiscompet_2019-07-24.zip)

