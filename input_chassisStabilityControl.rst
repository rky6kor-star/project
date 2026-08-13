Isuzu CAN Signal Mapping: ChassisStabilityControl
=================================================

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EspLongPrefillState
   :da_has_parameter:
   :derives: FOT_VGI_IN_EspLongPrefillState, CB_128425
   :da_safety_integrity: ASIL B
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_espLongPrefillState

   | CAN Signal Name
   | ---------------
   | ABS_GS::AEB_Active

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> PrefillState::NotActive (0)
   | 1 -> PrefillState::NotActive (0)
   | 2 -> PrefillState::NotActive (0)
   | 3 -> PrefillState::Active (1)
   | 4 -> PrefillState::NotActive (0)
   | 7 -> PrefillState::NotActive (0)

   | Core Signal Status
   | -------------
   | if CAN Raw Value is in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | LSA

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EspLongBrakePedalPressed
   :da_has_parameter:
   :derives: FOT_VGI_IN_EspLongBrakePedalPressed, CB_128262
   :da_safety_integrity: ASIL B
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_espLongBrakePedalPressed

   | CAN Signal Name
   | ---------------
   | EGS4::PT_Brk_Pdl_Dsc_Inpt_Stat

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | Brake not applied (0) -> EspLongBrakePedalPressed::notApplied
   | Brake applied (1) -> EspLongBrakePedalPressed::applied

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | AEx, MCAM Long, ACC, ALC, DDD
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EspLongBrakePressure
   :derives: FOT_VGI_IN_EspLongBrakePressure, CB_128381
   :da_safety_integrity: QM
   :da_test_platform: BSW_HoL
   :da_general_comment: Resolution on CAN: 75 kPa = 0.75 bar. Required resolution on VGI: 0.25 bar -> cannot be met.
   :da_req_category: REQ
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_espLongBrakePressure

   | CAN Signal Name
   | ---------------
   | ABS_BS::Master_Cylinder_Press

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | if CAN Raw Value <= 0xff
   | CSV = CAN Raw Value * 75 kPa * 0.01 bar/kPa

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xff
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | LKS, LSS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EspLongYawRateStabilisationState
   :da_has_parameter:
   :derives: FOT_VGI_IN_EspLongYawRateStabilisationState, CB_128409
   :da_safety_integrity: ASIL B
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_espLongYawRateStabilisationState

   | CAN Signal Name
   | ---------------
   | ABS_GS_3::ESC_Status

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Available (1)
   | 2 -> notAvailable (0)
   | 5 -> notAvailable (0)

   | Core Signal Status
   | -------------
   | if CAN Raw Value is in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Lat

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_VcuLongAccelPedalPosition
   :da_has_parameter:
   :derives: FOT_VGI_IN_VcuLongAccelPedalPosition, CB_128350
   :da_safety_integrity: ASIL B
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_vcuLongAccelPedalPosition

   | CAN Signal Name
   | ---------------
   | PPEI_EGS1::Accel_Actual_Posi

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | if CAN Raw Value <= 0xfa
   | CSV = CAN Raw Value * 0.4

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xfa
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | AEx, TLA, ACC, DDD, LSS
   | MCA (1P), PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_VcuLongAccelPedalOverride
   :da_has_parameter:
   :derives: FOT_VGI_IN_VcuLongAccelPedalOverride, CB_128276
   :da_safety_integrity: ASIL B
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_vcuLongAccelPedalOverride

   | CAN Signal Name
   | ---------------
   | EGS4::engine_torque_mode

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0:Low idle governor/no request (default mode) -> VcuLongAcceleratorPedalOverride::noDriverReq
   | 1:Accelerator pedal / operator selection ->      VcuLongAcceleratorPedalOverride::driverReqGreaterThanLmcReqAndLessThanLmcLimReq
   | 2:Cruise control ->                              VcuLongAcceleratorPedalOverride::noDriverReq
   | 3:PTO governor ->                                VcuLongAcceleratorPedalOverride::noDriverReq
   | 4:Road speed govemor ->                          VcuLongAcceleratorPedalOverride::noDriverReq
   | 5:ASR control ->                                 VcuLongAcceleratorPedalOverride::noDriverReq
   | 6:Transmission control ->                        VcuLongAcceleratorPedalOverride::noDriverReq
   | 7:ABS control ->                                 VcuLongAcceleratorPedalOverride::noDriverReq
   | 8:Torque limiting ->                             VcuLongAcceleratorPedalOverride::noDriverReq
   | 9:High speed govemor ->                          VcuLongAcceleratorPedalOverride::noDriverReq
   | A:Braking system ->                              VcuLongAcceleratorPedalOverride::noDriverReq

   | Core Signal Status
   | -------------
   | if CAN Raw Value in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | TLA, ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EspLongParkBrakeState
   :da_has_parameter:
   :derives: FOT_VGI_IN_EspLongParkBrakeState, CB_128423
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: No
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_espLongParkBrakeState

   | CAN Signal Name
   | ---------------
   | ABS_LR::EPB_Active_Lighting_Request

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> EspLongParkBrakeState::released
   | 2 -> EspLongParkBrakeState::closed
   | Change from 0 to 1 -> EspLongParkBrakeState::releasing
   | Change from 2 to 1 -> EspLongParkBrakeState::locking
   | 3 -> EspLongParkBrakeState::undefined

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0x3
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Long

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EspLongParkBrakeSwitchState
   :da_has_parameter:
   :derives: FOT_VGI_IN_EspLongParkBrakeSwitchState, CB_128637
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Obsolete
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_espLongParkBrakeSwitchState

   | CAN Signal Name
   | ---------------
   | METER_AirTemp::Park_Brake_SW_Act

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> EspLongParkBrakeSwitchState::release
   | 1 -> EspLongParkBrakeSwitchState::apply
   | 2 -> EspLongParkBrakeSwitchState::neutral

   | Core Signal Status
   | -------------
   | if CAN Raw Value is in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | -

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EspLongNoBrakeTorque
   :da_has_parameter:
   :derives: FOT_VGI_IN_EspLongNoBrakeTorque, CB_128427
   :da_safety_integrity: ASIL B
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_espLongNoBrakeTorque

   | CAN Signal Name
   | ---------------
   | ABS_GS_3::ACC_Active

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> EspLongNoBrakeTorque::noBrakeTorque
   | 1 -> EspLongNoBrakeTorque::brakeTorque
   | 2 -> EspLongNoBrakeTorque::brakeTorque
   | 3 -> EspLongNoBrakeTorque::brakeTorque
   | 15 -> EspLongNoBrakeTorque::noBrakeTorque

   | Core Signal Status
   | -------------
   | if CAN Raw Value in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Long

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EspLongVehicleStandstill
   :da_has_parameter:
   :derives: FOT_VGI_IN_EspLongVehicleStandstill, CB_859240, CB_859241, CB_859247, CB_859248
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: The calculation of value == 1 (standstill) is done internally, so no COM mapping is needed.
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_espLongVehicleStandstill

   | CAN Signal Name
   | ---------------
   | ABS_WS2::Wheel_Speed_FrontLeft
   | ABS_WS2::Wheel_Speed_FrontRight
   | ABS_WS3::Wheel_Speed_RearLeft
   | ABS_WS3::Wheel_Speed_RearRight

   | Core Signal Value
   | ------------
   | IF Wheel_Speed_x < 0.01 mps for at least 2 wheels -> EspLongVehicleStandStill::standstill
   | ELSE -> EspLongVehicleStandStill::notStandstill

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xfaff
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EspLongBrakePedalPosition
   :da_has_parameter:
   :derives: FOT_VGI_IN_EspLongBrakePedalPosition, CB_128381
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Obsolete
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_espLongBrakePedalPosition

   | CAN Signal Name
   | ---------------
   | ABS_BS::Master_Cylinder_Press

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xff
   | CSV = CAN Raw Value * 75

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xff
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | none

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_VcuLongPowertrainOperationState
   :da_has_parameter:
   :derives: FOT_VGI_IN_VcuLongPowertrainOperationState, CB_128279
   :da_safety_integrity: ASIL B
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_vcuLongPowertrainOperationState

   | CAN Signal Name
   | ---------------
   | ISS_REQ::ISS_Status

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> VcuLongPowertrainOperationState::ready
   | 1 -> VcuLongPowertrainOperationState::passive
   | 2 -> VcuLongPowertrainOperationState::passive
   | 4 -> VcuLongPowertrainOperationState::passive
   | 5 -> VcuLongPowertrainOperationState::passive
   | 8 -> VcuLongPowertrainOperationState::off
   | 0xF -> VcuLongPowertrainOperationState::off

   | Core Signal Status
   | -------------
   | if CAN Raw Value in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Long

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_VcuLongPowertrainEngagementState
   :da_has_parameter:
   :derives: FOT_VGI_IN_VcuLongPowertrainEngagementState, CB_128263
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_vcuLongPowertrainEngagementState

   | CAN Signal Name
   | ---------------
   | EGS4::Clth_SW_Stat
   | EGS4::Clth_SW_Stat2
   | EGS4::N_SW_Stat
   | TGS1::AT_Gear_Shft_Dirct

   | Core Signal Value
   | ------------
   | in case of MT variant (shall be identified by vehicle parameter)

   | VcuLongPowertrainEngagementState::engagementInProgress when Clth_SW_Stat is 0x1 or Clth_SW_Stat2 is 0x1 or N_SW_Stat is 0x1

   | VcuLongPowertrainEngagementState::engaged(2U) when all CAN signals are 0x0

   | Core Signal Status
   | -------------
   | if Clth_SW_Stat is 0x1 or Clth_SW_Stat2 is 0x1 or N_SW_Stat is 0x1 or (clth_SW_Stat is 0x0 and Clth_SW_Stat2 is 0x0 and N_SW_Stat is 0x0)
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Long

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EpsLatDriverSteeringTorque
   :da_has_parameter:
   :derives: FOT_VGI_IN_EpsLatDriverSteeringTorque, CB_128979
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_epsLatDriverSteeringTorque

   | CAN Signal Name
   | ---------------
   | EPS_REQ_4::Torque_Sensor

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xfa0
   | CSV = (CAN Raw Value * 0.01) + (-20.0)

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xfa0
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Lat, ALC, EST, LSS, LKS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EpsLatDriverSteeringTorqueStatus
   :da_has_parameter:
   :derives: FOT_VGI_IN_EpsLatDriverSteeringTorqueStatus, CB_128979
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_epsLatDriverSteeringTorqueStatus

   | CAN Signal Name
   | ---------------
   | EPS_REQ_4::Torque_Sensor

   | Core Signal Value
   | ------------
   | if Torque_Sensor <= 0xfa0
   | CSV = EpsLatDriverSteeringTorqueStatus::valid
   | else
   | CSV = EpsLatDriverSteeringTorqueStatus::invalid

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | ALC, LSS, LKS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EpsLatAngleControllerIntTrqMin
   :da_has_parameter:
   :derives: FOT_VGI_IN_EpsLatAngleControllerIntTrqMin
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: No
   :da_security_relevance: No
   :da_status: Submitted
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_epsLatAngleControllerIntTrqMin

   | CAN Signal Name
   | ---------------
   | N/A

   | Core Signal Value
   | ------------
   | CSV = -4

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | MCAM Lat

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EpsLatAngleControllerIntTrqMax
   :da_has_parameter:
   :derives: FOT_VGI_IN_EpsLatAngleControllerIntTrqMax
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: No
   :da_security_relevance: No
   :da_status: Submitted
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_epsLatAngleControllerIntTrqMax

   | CAN Signal Name
   | ---------------
   | N/A

   | Core Signal Value
   | ------------
   | CSV = 4

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | MCAM Lat

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EpsLatDrivingStatus
   :da_has_parameter:
   :derives: FOT_VGI_IN_EpsLatDrivingStatus, CB_128972
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_epsLatDrivingStatus

   | CAN Signal Name
   | ---------------
   | EPS_REQ_3::EPS_ADAS_Status

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> not available (0)
   | 1 -> available for control (1)
   | 2 -> available for control (1)
   | 3 -> error detected (2)
   | 4 -> error detected (2)

   | Core Signal Status
   | -------------
   | if CAN Raw Value is in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Lat

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EpsLatAngleControllerTorqueActual
   :da_has_parameter:
   :derives: FOT_VGI_IN_EpsLatAngleControllerTorqueActual, CB_265030
   :da_safety_integrity: ASIL B
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
   :da_security_relevance: No
   :da_status: Agreed
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_epsLatAngleControllerTorqueActual

   | CAN Signal Name
   | ---------------
   | EPS_REQ_4::EPS_LSS_Torque

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xfa0
   | CSV = (CAN Raw Value * 0.01) + (-20.0)

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xfa0
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Lat
