### Update 1:
- vehicle spawns tweaked and updated
- police are now horizon island defence force

### Update 0:
- Increased resistance cap speed by 4x when all NATO soldiers are dead (OT_fn_NATOQRF)
- added rhsusaf vehicles to nato spawning capabilities (tanks, planes, boats, helis, apcs, transport, ground and police support, etc) (OT_fn_initVar) (TANOA, ALTIS, MALDEN)
- nato now uses RHSUSAF faction groups for QRF's (OT_fn_NATOGroundForces, OT_fn_NATOAPCInsertion, OT_fn_NATOSupportRecon, OT_fn_SupportSniper, OT_fn_NATOMissionReconDestroy, OT_fn_NATOMissionDeployFOB)
- nato now uses RHSUSAF usarmy units to populate objectives (OT_fn_initNATO)
- nvg's are no longer illegal (fn_wantedLoop)
- having a holstered weapon in a vehicle will not make the player wanted (fn_wantedLoop)
- resources are now used to send ground forces by land first (OT_fnc_NATOQRF)