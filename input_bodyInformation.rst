Isuzu CAN Signal Mapping: BodyInformation
=========================================

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EngineSpeed
   :da_has_parameter:
   :derives: FOT_VGI_IN_EngineSpeed, CB_128349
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
   | m_EngineSpeed

   | CAN Signal Name
   | ---------------
   | PPEI_EGS1::Eng_Speed

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFAFF
   | CSV = CAN Raw Value * 0.125

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFAFF
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Long

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EngineStart
   :da_has_parameter:
   :derives: FOT_VGI_IN_EngineStart, CB_128279
   :da_safety_integrity: ASIL B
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
   | m_engineStart

   | CAN Signal Name
   | ---------------
   | ISS_REQ::ISS_Status

   | Core Signal Value
   | ------------
   | -

   | Core Signal Status
   | -------------
   | -

   | Users
   | -----
   | -

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_PowerMode
   :da_has_parameter:
   :derives: FOT_VGI_IN_PowerMode, CB_128610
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
   | m_powerMode

   | CAN Signal Name
   | ---------------
   | BCM_S3::IG_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | Switch off (0) -> PowerMode::keyOut
   | Switch on (1) -> PowerMode::run

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | AEx, EMS, ALC, EST, LSS, LKS, ACC, DDD
   | PDC (1P), MCA (1P), RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SeatBeltDriverState
   :da_has_parameter:
   :derives: FOT_VGI_IN_SeatBeltDriverState, CB_128721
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
   | m_seatBeltDriverState

   | CAN Signal Name
   | ---------------
   | OCCUPANT_STATUS::Driver_Seat_belt_SW_Act

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | Off (fitted) (0) -> SeatBeltState::buckled
   | On (not fitted) (1) -> SeatBeltState::unbuckled

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | AEx, ACC, DDD, LKS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_DoorFrontLeftState
   :da_has_parameter:
   :derives: FOT_VGI_IN_DoorFrontLeftState, CB_405251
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
   | m_doorFrontLeftState

   | CAN Signal Name
   | ---------------
   | BCM_ES::C_AS_DOOR
   | BCM_ES_1::C_DR_DOOR

   | Core Signal Value
   | ------------
   | If Parameter Drive Type (ID: 108) is LHD, use C_DR_DOOR
   | If Parameter Drive Type (ID: 108) is RHD, use C_AS_DOOR
   | CAN Raw Value -> Core Signal Value
   | Door Closed (0) -> Closed
   | Door Open (1)   -> Open

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_DoorFrontRightState
   :da_has_parameter:
   :derives: FOT_VGI_IN_DoorFrontRightState, CB_405251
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
   | m_doorFrontRightState

   | CAN Signal Name
   | ---------------
   | BCM_ES::C_AS_DOOR
   | BCM_ES_1::C_DR_DOOR

   | Core Signal Value
   | ------------
   | If Parameter Drive Type (ID: 108) is LHD, use C_AS_DOOR
   | If Parameter Drive Type (ID: 108) is RHD, use C_DR_DOOR
   | CAN Raw Value -> Core Signal Value
   | Door Closed (0) -> Closed
   | Door Open (1)   -> Open

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_DoorRearLeftState
   :da_has_parameter:
   :derives: FOT_VGI_IN_DoorRearLeftState, CB_128521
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
   | m_doorRearLeftState

   | CAN Signal Name
   | ---------------
   | BCM_ES::C_RL_DOOR

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | Door Closed (0) -> Closed
   | Door Open (1)   -> Open

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_DoorRearRightState
   :da_has_parameter:
   :derives: FOT_VGI_IN_DoorRearRightState, CB_128520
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
   | m_doorRearRightState

   | CAN Signal Name
   | ---------------
   | BCM_ES::C_RR_DOOR

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | Door Closed (0) -> Closed
   | Door Open (1)   -> Open

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SpeedUnit
   :da_has_parameter:
   :derives: FOT_VGI_IN_SpeedUnit, CB_128388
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
   | m_speedUnit

   | CAN Signal Name
   | ---------------
   | VSO::Digital_speed_meter_unit

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | km/h (0) -> SpeedUnit::kmh
   | mph (1) -> SpeedUnit::mph

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ALC, LSA, TLA, LSS, LKS, ACC, RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_VehicleSpeedDisplayed
   :da_has_parameter:
   :derives: FOT_VGI_IN_VehicleSpeedDisplayed, CB_128658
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
   | m_vehicleSpeedDisplayed

   | CAN Signal Name
   | ---------------
   | Meter_DS::Digital_display_1

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xfa
   | CSV = CAN Raw Value

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xfa
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ALC, EST, LSA, TLA, LSS, LKS, ACC, RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_VehicleSpeedPlausibility
   :da_has_parameter:
   :derives: FOT_VGI_IN_VehicleSpeedPlausibility, CB_128373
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
   | m_vehicleSpeedPlausibility

   | CAN Signal Name
   | ---------------
   | ABS_VS::Rear_Axle_Speed

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xfaff
   | CSV = CAN Raw Value * 0.00390625

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xfaff
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | VME (1P), MP (1P), USSPER (1P), MCA (1P), PDC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AirTemperature
   :da_has_parameter:
   :derives: FOT_VGI_IN_AirTemperature, CB_128632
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
   | m_airTemperature

   | CAN Signal Name
   | ---------------
   | METER_AirTemp::Out_AirTemp_Crct_Val

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xb4
   | CSV = (CAN Raw Value * 0.5) - 40

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xb4
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MP (1P), USSPER (1P), RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_GearPositionAutomaticGearbox
   :da_has_parameter:
   :derives: FOT_VGI_IN_GearPositionAutomaticGearbox, CB_128359, CB_128614, CB_128615, CB_128616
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
   | m_gearPositionAutomaticGearbox

   | CAN Signal Name
   | ---------------
   | TGS1::TM_Estmt_Gear
   | BCM_S3::P_position_Switch
   | BCM_S3::R_position_Switch
   | BCM_S3::Neutral_Switch_Status

   | Core Signal Value
   | ------------
   | If Parameter Transmission Type (ID: 119) is 6AT or 8AT, use TM_Estm_Gear.

   | If Parameter Transmission Type (ID: 119) is 8MT, use BCM_S3:: 0x403 message can be used.
   | - P_position_Switch -> Not available in MT.
   | - R_position_Switch -> Represents if the gear position is in Reverse.
   | - Neutral_Switch_Status -> Represents the gear position is in Neutral.
   | - If the gear position is neither R nor N, the gear position is in Drive.
   | ------------
   | TM_Estm_Gear enum mapping:
   | CAN Raw Value -> Core Signal Value
   | 7B:Reverse -> GearPositionAutomaticGearbox:r
   | 7D:Neutral -> GearPositionAutomaticGearbox:n
   | 7E:1st gear -> GearPositionAutomaticGearbox:d
   | 7F:2nd gear -> GearPositionAutomaticGearbox:d
   | 80:3rd gear -> GearPositionAutomaticGearbox:d
   | 81:4th gear -> GearPositionAutomaticGearbox:d
   | 82:5th gear -> GearPositionAutomaticGearbox:d
   | 83:6th gear -> GearPositionAutomaticGearbox:d
   | 84:7th gear -> GearPositionAutomaticGearbox:d
   | 85:8th gear -> GearPositionAutomaticGearbox:d
   | 86:9th (not used) -> GearPositionAutomaticGearbox:d
   | FB:Parking -> GearPositionAutomaticGearbox:p
   | FE:Gear range unknown, in the event of a fault -> GearPositionAutomaticGearbox:undefined
   | 00:Init Value -> GearPositionAutomaticGearbox:undefined

   | Core Signal Status
   | -------------
   | if CAN Raw Value is in mapping
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | AEx, MCAM Long, EMS, ALC, EST, LSA, ACC, LSS, LKS
   | VME (1P), MP (1P), USSPER (1P), CCP (1P), MCA (1P), PDC (1P), PFC (1P), RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_LightTurnIndicatorState
   :da_has_parameter:
   :derives: FOT_VGI_IN_LightTurnIndicatorState, CB_128708, CB_128594, CB_128595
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
   | m_lightTurnIndicatorState

   | CAN Signal Name
   | ---------------
   | COMB_OUT::Turn_SW_Position
   | BCM_S2::Comfort_Flash_L
   | BCM_S2::Comfort_Flash_R

   | Core Signal Value
   | ------------
   | if Turn_SW_Position == Left turn (1)
   |    CSV = LightTurnIndicatorState::turnLeft
   | else if Turn_SW_Position == Right turn (2)
   |    CSV = LightTurnIndicatorState::turnRight
   | else if Comfort_Flash_L == no output (0) && Comfort_Flash_R == no output (0)
   |    CSV = LightTurnIndicatorState::off
   | else if Comfort_Flash_L == output (1) && Comfort_Flash_R == no output (0)
   |    CSV = LightTurnIndicatorState::leftLaneChange
   | else if Comfort_Flash_L == no output (0) && Comfort_Flash_R == output (1)
   |    CSV = LightTurnIndicatorState::rightLaneChange

   | Core Signal Status
   | -------------
   | if any value is assigned to VGI
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ALC, AEx, LSA, TLA, LSS, LKS, RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_LightFrontFogState
   :da_has_parameter:
   :derives: FOT_VGI_IN_LightFrontFogState, CB_128551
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
   | m_lightFrontFogState

   | CAN Signal Name
   | ---------------
   | BCM_S1::FR_FOG_Output

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> off (2)
   | 1 -> on (1)
   | 2 -> failure (3)
   | 3 -> init (0)

   | Core Signal Status
   | -------------
   | If CAN Raw Value >= 0 AND CAN Raw Value <= 3
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | LSA, RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_LightRearFogState
   :da_has_parameter:
   :derives: FOT_VGI_IN_LightRearFogState, CB_128562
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
   | m_lightRearFogState

   | CAN Signal Name
   | ---------------
   | BCM_S1::RL_RR_FOG_Output

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> off (2)
   | 1 -> on (1)
   | 2 -> error (3)
   | 3 -> init (0)

   | Core Signal Status
   | -------------
   | If CAN Raw Value >= 0 AND CAN Raw Value <= 3
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | LSA, RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_LightHazardLightState
   :da_has_parameter:
   :derives: FOT_VGI_IN_LightHazardLightState, CB_128564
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
   | m_lightHazardLightState

   | CAN Signal Name
   | ---------------
   | BCM_S1::Hazard_switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | Switch off (0) -> LightHazardLightState::off
   | Switch on (1) -> LightHazardLightState::on

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ALC, EST, TLA, LSS, LKS, DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_CombiSwitchLightMode
   :da_has_parameter:
   :derives: FOT_VGI_IN_CombiSwitchLightMode, CB_128559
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
   | m_combiSwitchLightMode

   | CAN Signal Name
   | ---------------
   | BCM_S1::Auto_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Low Beam (3U)
   | 1 -> Auto Mode (1U)
   | 3 -> Auto Mode (1U)

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1 or 3
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | LSA

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_CombiSwitchManualHighBeamMode
   :da_has_parameter:
   :derives: FOT_VGI_IN_CombiSwitchManualHighBeamMode, CB_128558, CB_128560, CB_128561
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
   | m_combiSwitchManualHighBeamMode

   | CAN Signal Name
   | ---------------
   | BCM_S1::High_Beam_Switch
   | BCM_S1::Pass_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | High_Beam_Switch = Off (0) & Pass_Switch = off (0) -> off (0)
   | High_Beam_Switch = On (1) -> highBeam (1)
   | Pass_Switch = on (1) -> flash (2)

   | Core Signal Status
   | -------------
   | if High_Beam_Switch = 0 or 1 AND Pass_Switch = 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | LSA

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_CombSwWiperFrontState
   :da_has_parameter:
   :derives: FOT_VGI_IN_CombSwWiperFrontState, CB_128653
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
   | m_combSwWiperFrontState

   | CAN Signal Name
   | ---------------
   | BCM_S5::WiperSpeed

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off (0)
   | 1 -> Low (1)
   | 2 -> Low (1)
   | 3 -> High (2)

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1 or 2 or 3
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | LSA

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_CrashFront
   :da_has_parameter:
   :derives: FOT_VGI_IN_CrashFront, CB_128513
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
   | m_crashFront

   | CAN Signal Name
   | ---------------
   | ABS_GS2::MCB_Active

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0:MCB_NotActive -> (0) noCrash
   | 1:MCB_Active -> (1) crash


   | Core Signal Status
   | -------------
   | if CAN Raw Value in table
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | WSH


.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TrailerConnected
   :da_has_parameter:
   :derives: FOT_VGI_IN_TrailerConnected, CB_128623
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
   | m_trailerConnected

   | CAN Signal Name
   | ---------------
   | BCM_S3::TRAILER_MOD_PRESENCE

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | Switch off (0) -> TrailerConnected::trailerNotConnected
   | Switch on (1) -> TrailerConnected::trailerConnected

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ALC, AEx, ACC, PFC (1P), RSF, LSS, LKS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_GearBoxType
   :da_has_parameter:
   :derives: FOT_VGI_IN_GearBoxType, CB_154981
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
   | m_gearBoxType

   | Parameter
   | ---------------
   | #119 Transmission Type

   | Core Signal Value
   | ------------
   | EOL Parameter -> Core Signal Value:
   | 0 (Not Set)   -> 0 Unknown
   | 1 (6MT)       -> 2 Manual
   | 2 (8AT)       -> 1 Automatic
   | 3 (6MT Proto) -> 2 Manual
   | 4 (6AT Proto) -> 1 Automatic

   | Core Signal Status
   | -------------
   | If EOL Parameter <= 0x4
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ACC, PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TimeDateYear
   :da_has_parameter:
   :derives: FOT_VGI_IN_TimeDateYear, CB_152016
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
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_timeDateYear

   | CAN Signal Name
   | ---------------
   | METER_CLK_CAL::Year

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xfa then
   | CSV = CAN Raw Value + 1985
   | else
   | CSV = 0

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xfa then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TimeDateMonth
   :da_has_parameter:
   :derives: FOT_VGI_IN_TimeDateMonth, CB_152088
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
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_timeDateMonth

   | CAN Signal Name
   | ---------------
   | METER_CLK_CAL::Month

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> TImeDateMonth::january (0)
   | 1 -> TImeDateMonth::february (1)
   | 2 -> TImeDateMonth::march (2)
   | 3 -> TImeDateMonth::april (3)
   | 4 -> TImeDateMonth::may (4)
   | 5 -> TImeDateMonth::june (5)
   | 6 -> TImeDateMonth::july (6)
   | 7 -> TImeDateMonth::august (7)
   | 8 -> TImeDateMonth::september (8)
   | 9 -> TImeDateMonth::october (9)
   | 10 -> TImeDateMonth::november (10)
   | 11 -> TImeDateMonth::december (11)
   | else -> TImeDateMonth::unknown (12)

   | Core Signal Status
   | -------------
   | if CAN Raw Value in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TimeDateDay
   :da_has_parameter:
   :derives: FOT_VGI_IN_TimeDateDay, CB_152090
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
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_timeDateDay

   | CAN Signal Name
   | ---------------
   | METER_CLK_CAL::Day

   | Core Signal Value
   | ------------
   | if CAN Raw Value > 0 and CAN Raw Value <= 0x7F
   | CSV = floor(CAN Raw Value * 0.25)
   | else
   | CSV = Unknown (0)

   | Core Signal Status
   | -------------
   | if 0 < CAN Raw Value < 0x80 then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TimeDateHour
   :da_has_parameter:
   :derives: FOT_VGI_IN_TimeDateHour, CB_152091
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
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_timeDateHour

   | CAN Signal Name
   | ---------------
   | METER_CLK_CAL::Hour

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0x17 then
   | CSV = CAN Raw Value

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0x17 then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | RSF, DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TimeDateMinute
   :da_has_parameter:
   :derives: FOT_VGI_IN_TimeDateMinute, CB_152093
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
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_timeDateMinute

   | CAN Signal Name
   | ---------------
   | METER_CLK_CAL::Minute

   | Core Signal Value
   | ------------
   | if CAN Raw Value < 0x3C then
   | CSV = CAN Raw Value

   | Core Signal Status
   | -------------
   | if CAN Raw Value < 0x3C then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | RSF, DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TimeDateSecond
   :da_has_parameter:
   :derives: FOT_VGI_IN_TimeDateSecond, CB_129058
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
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_timeDateSecond

   | CAN Signal Name
   | ---------------
   | METER_CLK_CAL::Second

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xEF then
   | CSV = floor(CAN Raw Value * 0.25)

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xEF then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TimeDateType
   :da_has_parameter:
   :derives: FOT_VGI_IN_TimeDateType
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
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_timeDateType

   | CAN Signal Name
   | ---------------
   | N/A

   | Core Signal Value
   | ------------
   | CSV = 0x1 (localTime)

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TimeDateUtcOffset
   :da_has_parameter:
   :derives: FOT_VGI_IN_TimeDateUtcOffset, CB_129064, CB_129065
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
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_timeDateUtcOffset

   | CAN Signal Name
   | ---------------
   | METER_CLK_CAL::Local_minute_offset
   | METER_CLK_CAL::Local_hour_offset

   | Core Signal Value
   | ------------
   | if 0x42 <= CAN Raw Value (Local_minute_offset) <= 0xB8
   |    and 0x66 <= CAN Raw Value (Local_hour_offset) <= 0x94 then
   | CSV = (CAN Raw Value Local_hour_offset - 0x7D)
   |           + (CAN Raw Value Local_minute_offset - 0x7D)/60.0F
   | else
   | CSV = 0.0F

   | Core Signal Status
   | -------------
   | if 0x42 <= CAN Raw Value (Local_minute_offset) <= 0xB8
   |    and 0x66 <= CAN Raw Value (Local_hour_offset) <= 0x94 then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TrailerHitchState
   :da_has_parameter:
   :derives: FOT_VGI_IN_TrailerHitchState, CB_141006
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
   | m_trailerHitchState

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Parking Distance Control > Trailer Hitch Mode

   | Core Signal Value
   | ------------
   | CAN (User Customization Setting) value -> VGI
   | 1 -> Not present (0)
   | 2 -> Present and extended (2)
   | else -> Invalid (3)

   | Core Signal Status
   | -------------
   | if CAN Raw Value is in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MP (1P), USSPER (1P), CCP (1P),MCA (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_LightTurnIndicatorStateTimestampReception
   :da_has_parameter:
   :derives: FOT_VGI_IN_LightTurnIndicatorStateTimestampReception, CB_128705, CB_128577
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
   | m_lightTurnIndicatorStateTimestampReception

   | CAN Signal Name
   | ---------------
   | COMB_OUT::COMB_Output_Status
   | BCM_S2::Front_Wiper_Low_Switch

   | Core Signal Value
   | ------------
   | Value derived from reception time of the last one of
   | the following messages:
   | COMB_OUT
   | BCM_S2

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | SIT, ALC, AEx, LSA, TLA, LSS, LKS, RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_DmsState
   :da_has_parameter:
   :derives: FOT_VGI_IN_DmsStateV2, CB_141033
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
   | m_dmsState

   | CAN Signal Name
   | ---------------
   | DMS_MET_and_ADAS_REQ1::DMS_status

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0:DMS off -> 0: notAvailable
   | 1:DMS sense -> 1: available
   | 2:DMS not detected (long-term lost Camera Blockage) -> 2: error
   | 3:DMS malfunction -> 2: error

   | Core Signal Status
   | -------------
   | if in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | SIT, EST

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_DmsDriverDrowsinessLevel
   :da_has_parameter:
   :derives: FOT_VGI_IN_DmsDriverDrowsinessLevelV2, CB_141084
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
   | m_dmsDriverDrowsinessLevel

   | CAN Signal Name
   | ---------------
   | DMS_MET_and_ADAS_REQ1::DMS_Driver_state_2

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0:Normal -> 1: noDrowsiness
   | 1:Short off-road glances (Driving Task) -> 0: unknown
   | 2:Long Distraction (Driving Task) -> 0: unknown
   | 3:Short Distraction (Driving Task) -> 0: unknown
   | 4:Short off-road glances (Non-Driving Task) -> 0: unknown
   | 5:Long Distraction (Non-Driving Task) -> 0: unknown
   | 6:Short Distraction (Non-Driving Task) -> 0: unknown
   | 7:Phone Use -> 0: unknown
   | 8:Drowsiness -> 2: drowsiness
   | 9:Alcohol -> 6: alcohol
   | 10:Drug -> 7: drug
   | 11:Microsleep -> 3: microsleep
   | 12:Sleep -> 4: sleep
   | 13:Unresponsive -> 5: unresponsive
   | 14:Unknown -> 0: unknown
   | 62:Error -> 0: unknown
   | 63:Not Available -> 0: unknown

   | Core Signal Status
   | -------------
   | if CAN Raw Value in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | SIT, EST

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_DmsDriverDistraction
   :da_has_parameter:
   :derives: FOT_VGI_IN_DmsDriverDistractionV2, CB_141084
   :da_safety_integrity: ASIL B
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance:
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
   | m_dmsDriverDistraction

   | CAN Signal Name
   | ---------------
   | DMS_MET_and_ADAS_REQ1::DMS_Driver_state_2

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0:Normal -> 1: normal
   | 1:Short off-road glances(Driving Task) -> 2: offRoadGlancesDriving
   | 2:Long Distraction(Driving Task) -> 4: longDistraction
   | 3:Short Distraction(Driving Task) -> 5: shortDistraction
   | 4:Short off-road glances(Non-Driving Task) -> 3: offRoadGlancesNonDriving
   | 5:Long Distraction(Non-Driving Task) -> 4: longDistraction
   | 6:Short Distraction(Non-Driving Task) -> 5: shortDistraction
   | 7:Phone Use -> 6: phoneUse
   | 8:Drowsiness -> 0: unknown
   | 9:Alcohol -> 0: unknown
   | 10:Drug -> 0: unknown
   | 11:Microsleep -> 0: unknown
   | 12:Sleep -> 0: unknown
   | 13:Unresponsive -> 0: unknown
   | 14:Unknown -> 0: unknown
   | 62:Error -> 0: unknown
   | 63:Not Available -> 0: unknown

   | Core Signal Status
   | -------------
   | if CAN Raw Value in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | SIT
