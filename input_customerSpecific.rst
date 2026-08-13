Isuzu CAN Signal Mapping: Input Customer Specific Interface
===========================================================

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_VcuLongCrankshaftTorqueActual
   :da_has_parameter:
   :derives: FOT_CSI_IN_VcuLongCrankshaftTorqueActual, CB_128333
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
   | m_vcuLongCrankshaftTorqueActual

   | CAN Signal Name
   | ---------------
   | PTEI_ETS::Eng_Actul_Std_Stat_Trq

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xfff
   | CSV = CAN Raw Value * 0.5 - 848

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xfff
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Long

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AmbientBrightness
   :da_has_parameter:
   :derives: FOT_CSI_IN_AmbientBrightness, CB_128652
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
   | m_ambientBrightness

   | CAN Signal Name
   | ---------------
   | BODY_CONTROL_STATUS_5::AmbientBrightness

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0x4b0
   | CSV = CAN Raw Value

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0x4b0
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | LSA

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ParkingEmergencyBrakingSetting
   :da_has_parameter:
   :derives: FOT_CSI_IN_ParkingEmergencyBrakingSetting, CB_128652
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
   | m_parkingEmergencyBrakingSetting

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Parking Emergency Braking > Mode

   | Core Signal Value
   | ------------
   | CAN (User Customization Setting) value -> Core Signal Value:
   | 1 (Enable) -> 0 (Enable)
   | 2 (Disable) -> 1 (Disable)

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 1 or 2:
   | m_state = valid
   | else:
   | m_state = senderError

   | Users
   | -----
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_RadarOffSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_RadarOffSwitch, CB_128627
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
   | m_radarOffSwitch

   | CAN Signal Name
   | ---------------
   | BCM_S3::Radar_OFF_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value:
   | 0 (Off) -> 0 (Off)
   | 1 (On) -> 1 (On)

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 0 or 1:
   | m_state = valid
   | else:
   | m_state = senderError

   | Users
   | -----
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ParkingDistanceControlFrontSetting
   :da_has_parameter:
   :derives: FOT_CSI_IN_ParkingDistanceControlFrontSetting, CB_128652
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
   | m_parkingDistanceControlFrontSetting

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Parking Distance Control > Front

   | Core Signal Value
   | ------------
   | CAN (User Customization Setting) value -> Core Signal Value:
   | 1 (Enable) -> 0 (Enable)
   | 2 (Disable) -> 1 (Disable)

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 1 or 2:
   | m_state = valid
   | else:
   | m_state = senderError

   | Users
   | -----
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ParkingDistanceControlRearSetting
   :da_has_parameter:
   :derives: FOT_CSI_IN_ParkingDistanceControlRearSetting, CB_128652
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
   | m_parkingDistanceControlRearSetting

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Parking Distance Control > Rear

   | Core Signal Value
   | ------------
   | CAN (User Customization Setting) value -> Core Signal Value:
   | 1 (Enable) -> 0 (Enable)
   | 2 (Disable) -> 1 (Disable)

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 1 or 2:
   | m_state = valid
   | else:
   | m_state = senderError

   | Users
   | -----
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ParkingDistanceControlVolumeSetting
   :da_has_parameter:
   :derives: FOT_CSI_IN_ParkingDistanceControlVolumeSetting, CB_128652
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
   | m_parkingDistanceControlVolumeSetting

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Parking Distance Control > Volume

   | Core Signal Value
   | ------------
   | CAN (User Customization Setting) value ->  Core Signal Value:
   | 1 (Level 1) -> 0 (Level 1)
   | 2 (Level 2) -> 1 (Level 2)
   | 3 (Level 3) -> 2 (Level 3)

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 1 or 2 or 3:
   | m_state = valid
   | else:
   | m_state = senderError

   | Users
   | -----
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AbsWspifTimestamp
   :da_has_parameter:
   :derives: FOT_CSI_IN_AbsWspifTimestamp, CB_128461, CB_128463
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
   | m_absWspifTimestamp

   | CAN Signal Name
   | ---------------
   | ABS_WSPIF::Wheel_Spd_Pls_Count_FrLeft, ABS_WSPIF::Wheel_Spd_Pls_Count_FrRight

   | Core Signal Value
   | ------------
   | Reception time of ABS_WSPIF CAN message

   | Latest reception time of CAN message (Hex CAN message ID - See: column H) in ECU local time.
   | Unit: ns

   | Core Signal Status
   | -------------
   | m_state = valid (valid from #4.0, no state before that)

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AbsWspirTimestamp
   :da_has_parameter:
   :derives: FOT_CSI_IN_AbsWspirTimestamp, CB_128466, CB_128468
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
   | m_absWspirTimestamp

   | CAN Signal Name
   | ---------------
   | ABS_WSPIR::Wheel_Spd_Pls_Count_RrLef, ABS_WSPIR:: Wheel_Spd_Pls_Count_RrRight

   | Core Signal Value
   | ------------
   | Reception time of ABS_WSPIR CAN message

   | Latest reception time of CAN message (Hex CAN message ID - See: column H) in ECU local time.
   | Unit: ns

   | Core Signal Status
   | -------------
   | m_state = valid (valid from #4.0, no state before that)

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AbsWsTimestamp
   :da_has_parameter:
   :derives: FOT_CSI_IN_AbsWsTimestamp, CB_859247, CB_859248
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
   | m_absWsTimestamp

   | CAN Signal Name
   | ---------------
   | ABS_WS3::Wheel_Speed_RearLeft, ABS_WS3::Wheel_Speed_RearRight

   | Core Signal Value
   | ------------
   | Reception time of ABS_WS3 CAN message

   | Latest reception time of CAN message (Hex CAN message ID - See: column H) in ECU local time.
   | Unit: ns

   | Core Signal Status
   | -------------
   | m_state = valid (valid from #4.0, no state before that)

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelRollingDirTimestamp
   :da_has_parameter:
   :derives: FOT_CSI_IN_WheelRollingDirTimestamp, CB_859270
   :da_safety_integrity:
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance:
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
   | m_wheelRollingDirTimestamp

   | CAN Signal Name
   | ---------------
   | ABS_VC2::Driving_Direction

   | Core Signal Value
   | ------------
   | Reception of Wheel Rolling Direction signal

   | Core Signal Status
   | -------------
   | m_state = valid (valid from #4.0, no state before that)

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SasAsagTimestamp
   :da_has_parameter:
   :derives: FOT_CSI_IN_SasAsagTimestamp, CB_128396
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
   | m_sasAsagTimestamp

   | CAN Signal Name
   | ---------------
   | SAS_ASAG::Steering_Wheel_Absolute_Angle

   | Core Signal Value
   | ------------
   | Reception time of SAS_ASAG CAN message
   | Latest reception time of CAN message (Hex CAN message ID - See: column H) in ECU local time.
   | Unit: ns

   | Core Signal Status
   | -------------
   | m_state = valid (valid from #4.0, no state before that)

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EpsReq3Timestamp
   :da_has_parameter:
   :derives: FOT_CSI_IN_EpsReq3Timestamp, CB_128970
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
   | m_epsReq3Timestamp

   | CAN Signal Name
   | ---------------
   | EPS_REQ_3::EPS_Angle

   | Core Signal Value
   | ------------
   | Reception time of EPS_REQ_3 CAN message
   | Latest reception time of CAN message (Hex CAN message ID - See: column H) in ECU local time.
   | Unit: ns

   | Core Signal Status
   | -------------
   | m_state = valid (valid from #4.0, no state before that)

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AbsVcTimestamp
   :da_has_parameter:
   :derives: FOT_CSI_IN_AbsVcTimestamp, CB_859267, CB_859268, CB_859269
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
   | m_absVcTimestamp

   | CAN Signal Name
   | ---------------
   | ABS_VC2::Longitudinal_Acceleration, ABS_VC2::Lateral_Acceleration, ABS_VC2::Vcl_Dynmc_YawRate

   | Core Signal Value
   | ------------
   | Reception time of ABS_VC2 CAN message
   | Latest reception time of CAN message (Hex CAN message ID - See: column H) in ECU local time.
   | Unit: ns

   | Core Signal Status
   | -------------
   | m_state = valid (valid from #4.0, no state before that)

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AbsVsTimestamp
   :da_has_parameter:
   :derives: FOT_CSI_IN_AbsVsTimestamp, CB_128373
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
   | m_absVsTimestamp

   | CAN Signal Name
   | ---------------
   | ABS_VS::Rear_Axle_Speed

   | Core Signal Value
   | ------------
   | Reception time of ABS_VS CAN message
   | Latest reception time of CAN message (Hex CAN message ID - See: column H) in ECU local time.
   | Unit: ns

   | Core Signal Status
   | -------------
   | m_state = valid (valid from #4.0, no state before that)

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AbsGsTimestamp
   :da_has_parameter:
   :derives: FOT_CSI_IN_AbsGsTimestamp, CB_859296, CB_859299, CB_859302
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
   | m_absGsTimestamp

   | CAN Signal Name
   | ---------------
   | ABS_GS_3::ABS_Active, ABS_GS_3::ABS_Status, ABS_GS_3::ESC_Active, ABS_GS_3::ESC_Status, ABS_GS_3::TCS_Active, ABS_GS_3::TCS_Status

   | Core Signal Value
   | ------------
   | Reception time of ABS_GS_3 CAN message
   | Latest reception time of CAN message (Hex CAN message ID - See: column H) in ECU local time.
   | Unit: ns

   | Core Signal Status
   | -------------
   | m_state = valid (valid from #4.0, no state before that)

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_Tgs1Timestamp
   :da_has_parameter:
   :derives: FOT_CSI_IN_Tgs1Timestamp, CB_128359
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
   | m_tgs1Timestamp

   | CAN Signal Name
   | ---------------
   | TGS1::TM_Estmt_Gear

   | Core Signal Value
   | ------------
   | Reception time of TGS1 CAN message
   | Latest reception time of CAN message (Hex CAN message ID - See: column H) in ECU local time.
   | Unit: ns

   | Core Signal Status
   | -------------
   | m_state = valid (valid from #4.0, no state before that)

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_BcmS3Timestamp
   :da_has_parameter:
   :derives: FOT_CSI_IN_BcmS3Timestamp, CB_128615, CB_128616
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
   | m_bcmS3Timestamp

   | CAN Signal Name
   | ---------------
   | BCM_S3::R_position_Switch, BCM_S3::Neutral_Switch_Status

   | Core Signal Value
   | ------------
   | Reception time of BCM_S3 CAN message
   | Latest reception time of CAN message (Hex CAN message ID - See: column H) in ECU local time.
   | Unit: ns

   | Core Signal Status
   | -------------
   | m_state = valid (valid from #4.0, no state before that)

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TsrVolume
   :da_has_parameter: QM
   :derives: FOT_CSI_IN_TsrVolumeSetting, CB_140990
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
   :da_verification_criteria: See object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_tsrVolumeSetting

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Traffic Sign Recognition > Volume

   | Core Signal Value
   | ------------
   | CAN (User Customization Setting) value -> Core Signal Value:
   | 1 (Level 1) -> 0 (Level 1)
   | 2 (Level 2) -> 1 (Level 2)
   | 3 (Level 3) -> 2 (Level 3)

   | Core Signal Status
   | -------------
   | if CAN Raw Value = 1 or 2 or 3:
   | m_state = valid
   | else:
   | m_state = senderError

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_DirIndL
   :da_has_parameter:
   :derives: FOT_CSI_IN_DirIndL, CB_128708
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
   | m_dirIndL

   | CAN Signal Name
   | ---------------
   | COMB_OUT::Turn_SW_Position

   | Core Signal Value
   | ------------
   | CAN -> Core Signal Value
   | 0 (Off) -> notSet (0)
   | 1 (Left) -> Set (1)
   | 2 (Right) -> notSet (0)

   | Core Signal Status
   | -------------
   | if value in table then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | SIT, DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_DirIndR
   :da_has_parameter:
   :derives: FOT_CSI_IN_DirIndR, CB_128708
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
   | m_dirIndR

   | CAN Signal Name
   | ---------------
   | COMB_OUT::Turn_SW_Position

   | Core Signal Value
   | ------------
   | CAN -> Core Signal Value
   | 0 (Off) -> notSet (0)
   | 1 (Left) -> notSet (0)
   | 2 (Right) -> set (1)

   | Core Signal Status
   | -------------
   | if value in table then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | SIT, DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SteeringLkasSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_SteeringLkasSwitch, CB_405267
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
   | m_steeringLkasSwitch

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEERING_LKAS_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | Switch off (0) -> SteeringLkasSwitch::switchOff
   | Switch on (1) -> SteeringLkasSwitch::switchOn
   | else -> SteeringLkasSwitch::switchOff

   | Core Signal Status
   | -------------
   | if not else case in switch then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | LSS, LKS, ALC, DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ClearanceWarningFrontEnabled
   :da_has_parameter:
   :derives: FOT_CSI_IN_ClearanceWarningFrontEnabled, CB_154951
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
   | m_clearanceWarningFrontEnabled

   | Parameter
   | ---------------
   | #89 Clearance Warning (Front)

   | Core Signal Value
   | ------------
   | EOL Parameter -> Core Signal Value:
   | 0 (off) -> 0 (off)
   | 1 (on) -> 1 (on)

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ClearanceWarningRearEnabled
   :da_has_parameter:
   :derives: FOT_CSI_IN_ClearanceWarningRearEnabled, CB_154952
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
   | m_clearanceWarningRearEnabled

   | Parameter
   | ---------------
   | #90 Clearance Warning (Rear)

   | Core Signal Value
   | ------------
   | EOL Parameter -> Core Signal Value:
   | 0 (off) -> 0 (off)
   | 1 (on) -> 1 (on)

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AccelerationPreventionFrontEnabled
   :da_has_parameter:
   :derives: FOT_CSI_IN_AccelerationPreventionFrontEnabled, CB_154955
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
   | m_lowSpeedAebFrontEnabled

   | Parameter
   | ---------------
   | #93 Low Speed AEB (Front

   | Core Signal Value
   | ------------
   | EOL Parameter -> Core Signal Value:
   | 0 (off) -> 0 (off)
   | 1 (on) -> 1 (on)

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AccelerationPreventionRearEnabled
   :da_has_parameter:
   :derives: FOT_CSI_IN_AccelerationPreventionRearEnabled, CB_154956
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
   | m_lowSpeedAebRearEnabled

   | Parameter
   | ---------------
   | #94 Low Speed AEB (Rear)

   | Core Signal Value
   | ------------
   | EOL Parameter -> Core Signal Value
   | 0 (off) -> 0 (off)
   | 1 (on) -> 1 (on)

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_LowSpeedAebFrontEnabled
   :da_has_parameter:
   :derives: FOT_CSI_IN_LowSpeedAebFrontEnabled, CB_154955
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
   | m_lowSpeedAebFrontEnabled

   | Parameter
   | ---------------
   | #93 Low Speed AEB (Front)

   | Core Signal Value
   | ------------
   | EOL Parameter -> Core Signal Value:
   | 0 (off) -> 0 (off)
   | 1 (on) -> 1 (on)

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_LowSpeedAebRearEnabled
   :da_has_parameter:
   :derives: FOT_CSI_IN_LowSpeedAebRearEnabled, CB_154956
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
   | m_lowSpeedAebRearEnabled

   | Parameter
   | ---------------
   | #94 Low Speed AEB (Rear)

   | Core Signal Value
   | ------------
   | EOL Parameter -> Core Signal Value:
   | 0 (off) -> 0 (off)
   | 1 (on) -> 1 (on)

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ClutchSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_ClutchSwitch, CB_128263, CB_128264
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
   | m_clutchSwitch

   | CAN Signal Name
   | ---------------
   | EGS4::Clth_SW_Stat
   | EGS4::Clth_SW_Stat_2

   | Core Signal Value
   | ------------
   | CAN -> VGI
   | Clth_SW_Stat::0x0 && Clth_SW_Stat_2::0x0 -> released (0)
   | Clth_SW_Stat::0x1 && Clth_SW_Stat_2::0x0 -> lightlyPressed (1)
   | Clth_SW_Stat::0x0 && Clth_SW_Stat_2::0x1 -> deeplyPressed (2)
   | Clth_SW_Stat::0x1 && Clth_SW_Stat_2::0x1 -> deeplyPressed (2)

   | Core Signal Status
   | -------------
   | if Clth_SW_Stat is 0 or 1 and Clth_SW_Stat_2 is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EspLongBrakeForceActual
   :da_has_parameter:
   :derives: FOT_CSI_IN_EspLongBrakeForceActual, CB_459320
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
   | m_espLongBrakeForceActual

   | CAN Signal Name
   | ---------------
   | ABS_BS2::Target_Brake_Force

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0x3223E0
   | CSV = CAN Raw Value * 0.03125

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0x3223E0
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Long

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_CruiseDisableStatus
   :da_has_parameter:
   :derives: FOT_CSI_IN_CruiseDisableStatus, CB_128275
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
   | m_cruiseDisableStatus

   | CAN Signal Name
   | ---------------
   | EGS4::Cruise_Disable_Status

   | Core Signal Value
   | ------------
   | CAN -> VGI
   | 0x0 (OFF) -> 0 (off)
   | 0x1 (CRS_loss) -> 1 (cruiseLoss)
   | 0x2 (CRS_hrs_off) -> 2 (cruiseHarshOff)
   | 0x4 (CRS_SMT_off) -> 3 (cruiseSmoothOff)

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0x0 or 0x1 or 0x2 or 0x4
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AlcModeSetting
   :da_has_parameter:
   :derives: FOT_CSI_IN_AlcModeSetting, CB_140995, CB_128873, CB_128874, CB_128876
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
   :da_ticket: ETISZ-5769
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_alcModeSetting

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Lane Change Assist > Mode

   | Core Signal Value
   | ------------
   | CAN -> VCSI
   | Enable (1) -> AlcModeSetting::enabled
   | Disable (2) -> AlcModeSetting::disabled

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 1 or 2
   | state = valid
   | else
   | state = senderError

   | Users
   | -----
   | ALC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ExtendedAutoResumeTimeSetting
   :da_has_parameter:
   :derives: FOT_CSI_IN_ExtendedAutoResumeTimeSetting, FOT_CSI_OUT_ExtendedAutoResumeTimeSetting, CB_140993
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
   | m_extendedAutoResumeTimeSetting

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Adaptive Cruise Control > Extended Auto Resume

   | Core Signal Value
   | ------------
   | CAN -> VCSI
   | 1 (Enable) -> 1 (Enable)
   | 2 (Disable) -> 0 (Disable)

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 1 or 2
   | state = valid
   | else
   | state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SpeedLimiterModeSetting
   :da_has_parameter:
   :derives: FOT_CSI_IN_SpeedLimiterModeSetting, FOT_CSI_OUT_SpeedLimiterModeSetting, CB_140992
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
   | m_speedLimiterModeSetting

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Speed Limiter > Mode

   | Core Signal Value
   | ------------
   | CAN -> VCSI
   | 1 (Intelligent) -> intelligent
   | 2 (Manual) -> manual

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 1 or 2
   | state = valid
   | else
   | state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SlSpeedLimitOffsetSetting
   :da_has_parameter:
   :derives: FOT_CSI_IN_SlSpeedLimitOffsetSetting, FOT_CSI_OUT_SlSpeedLimitOffsetSetting, CB_140992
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
   | m_slSpeedLimitOffsetSetting

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Speed Limiter > Intelligent Speed Limit Offset

   | Core Signal Value
   | ------------
   | CAN -> VCSI
   | -10km/h(-5mph) -> minus10Kph5Mph
   | -8km/h(-4mph) -> minus8Kph4Mph
   | -6km/h(-3mph) -> minus6Kph3Mph
   | -4km/h(-2mph) -> minus4Kph2Mph
   | -2km/h(-1mph) -> minus2Kph1Mph
   | 0km/h(0mph) -> noOffset
   | 2km/h(1mph) ->plus2Kph1Mph
   | 4km/h(2mph) -> plus4Kph2Mph
   | 6km/h(3mph) -> plus6Kph3Mph
   | 8km/h(4mph) -> plus8Kph4Mph
   | 10km/h(5mph) -> plus10Kph5Mph

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 1 or 2
   | state = valid
   | else
   | state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_DriverDoorState
   :da_has_parameter:
   :derives: FOT_CSI_IN_DriverDoorState, CB_405251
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
   | m_driverDoorState

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::C_DR_DOOR

   | Core Signal Value
   | ------------
   | 1:1

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_DddState
   :da_has_parameter:
   :derives: FOT_CSI_IN_DddState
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
   | m_dddState

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > AttentionAssist > Mode

   | Core Signal Value
   | ------------
   | 1:1

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EpsAngle
   :da_has_parameter:
   :derives: FOT_CSI_IN_EpsAngle, CB_128970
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
   | m_epsAngle

   | CAN Signal Name
   | ---------------
   | EPS_REQ_3::EPS_Angle

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xfb00
   | CSV = CAN Raw * 1/1024 + -31.375

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xfb00 then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EpsTorque
   :da_has_parameter:
   :derives: FOT_CSI_IN_EpsTorque, CB_128978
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
   | m_epsTorque

   | CAN Signal Name
   | ---------------
   | EPS_REQ_4::EPS_Torque

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xfaa7
   | CSV = CAN Raw * 0.01  + -327.67

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xfaa7 then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_HeadLampSwitchState
   :da_has_parameter:
   :derives: FOT_CSI_IN_HeadLampSwitch, CB_128558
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
   | m_headLampSwitchState

   | CAN Signal Name
   | ---------------
   | BCM_S1::Head_lamp_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_FrontWasherSwitchState
   :da_has_parameter:
   :derives: FOT_CSI_IN_FrontWasherSwitch, CB_128581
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
   | m_frontWasherSwitchState

   | CAN Signal Name
   | ---------------
   | BCM_S2::Front_Washer_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_RearWasherSwitchState
   :da_has_parameter:
   :derives: FOT_CSI_IN_RearWasherSwitch, CB_128587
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
   | m_rearWasherSwitchState

   | CAN Signal Name
   | ---------------
   | BCM_S2::Rear_Washer_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_FrontWiperLowSwitchState
   :da_has_parameter:
   :derives: FOT_CSI_IN_FrontWiperLowSwitch, CB_128577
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
   | m_frontWiperLowSwitchState

   | CAN Signal Name
   | ---------------
   | BCM_S2::Front_Wiper_Low_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_FrontWiperHighSwitchState
   :da_has_parameter:
   :derives: FOT_CSI_IN_FrontWiperHighSwitch, CB_128578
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
   | m_frontWiperHighSwitchState

   | CAN Signal Name
   | ---------------
   | BCM_S2::Front_Wiper_High_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_FrontWiperCamSwitchState
   :da_has_parameter:
   :derives: FOT_CSI_IN_FrontWiperCamSwitch, CB_128579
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
   | m_frontWiperCamSwitchState

   | CAN Signal Name
   | ---------------
   | BCM_S2::Front_Wiper_Cam_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_RearWiperOnSwitchState
   :da_has_parameter:
   :derives: FOT_CSI_IN_RearWiperOnSwitch, CB_128584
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
   | m_rearWiperOnSwitchState

   | CAN Signal Name
   | ---------------
   | BCM_S2::Rear_Wiper_On_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TailSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_TailSwitch, CB_128557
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
   | m_tailSwitch

   | CAN Signal Name
   | ---------------
   | BCM_S1::Tail_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_HighBeamSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_HighBeamSwitch, CB_128560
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
   | m_highBeamSwitch

   | CAN Signal Name
   | ---------------
   | BCM_S1::High_Beam_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_PassSwitchState
   :da_has_parameter:
   :derives: FOT_CSI_IN_PassSwitch, CB_128561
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
   | m_passSwitchState

   | CAN Signal Name
   | ---------------
   | BCM_S1::Pass_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_RearFogSwitchState
   :da_has_parameter:
   :derives: FOT_CSI_IN_RearFogSwitch, CB_128563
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
   | m_rearFogSwitchState

   | CAN Signal Name
   | ---------------
   | BCM_S1::Rear_Fog_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_RrDefSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_RearDefrostSwitch, CB_128565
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
   | m_rrDefSwitch

   | CAN Signal Name
   | ---------------
   | BCM_S1::RR_DEF_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_StopLampSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_StopLampSwitch, CB_128568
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
   | m_stopLampSwitch

   | CAN Signal Name
   | ---------------
   | BCM_S1::Stop_Lamp_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_MeterL
   :da_has_parameter:
   :derives: FOT_CSI_IN_MeterLSwitch, CB_129079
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
   | m_meterL

   | CAN Signal Name
   | ---------------
   | MET_STRG_SW_INFO_LIN::Meter_L

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_MeterR
   :da_has_parameter:
   :derives: FOT_CSI_IN_MeterRSwitch, CB_129080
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
   | m_meterR

   | CAN Signal Name
   | ---------------
   | MET_STRG_SW_INFO_LIN::Meter_R

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_MeterCRotary
   :da_has_parameter:
   :derives: FOT_CSI_IN_MeterCRotarySwitch, CB_129082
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
   | m_meterCRotary

   | CAN Signal Name
   | ---------------
   | MET_STRG_SW_INFO_LIN::Meter_C_Rotary

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> CountUp1
   | 2 -> CountUp2
   | 3 -> CountUp3
   | 4 -> CountUp4
   | 5 -> CountUp5
   | 6 -> CountUp6
   | 7 -> CountUp7
   | 8 -> CountDown7
   | 9 -> CountDown6
   | 10 -> CountDown5
   | 11 -> CountDown4
   | 12 -> CountDown3
   | 13 -> CountDown2
   | 14 -> CountDown1

   | Core Signal Status
   | -------------
   | if CAN Raw Value is in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_MeterC
   :da_has_parameter:
   :derives: FOT_CSI_IN_MeterCSwitch, CB_129083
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
   :da_verification_criteria: see object text and linked details.
   :da_ticket:
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_meterC

   | CAN Signal Name
   | ---------------
   | MET_STRG_SW_INFO_LIN::Meter_C

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD, LSS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SteeringMainSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_SteeringMainSwitch, CB_405256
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
   | m_steeringMainSwitch

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEERING_MAIN_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SteeringCancelSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_SteeringCancelSwitch, CB_405257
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
   | m_steeringCancelSwitch

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEER_CANCEL_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SteeringSetOrPlusSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_SteeringSetOrPlusSwitch, CB_405258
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
   | m_steeringSetOrPlusSwitch

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEER_SETorPLUS_Sw

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SteeringSetOrMinusSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_SteeringSetOrMinusSwitch, CB_405259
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
   | m_steeringSetOrMinusSwitch

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEE_SETorMINUS_Sw

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SteeringResumeSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_SteeringResumeSwitch, CB_128603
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
   | m_steeringResumeSwitch

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEER_RESUME_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SteeringAccAdjustSwitch
   :da_has_parameter:
   :derives: FOT_CSI_IN_SteeringAccAdjustSwitch, CB_128604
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
   | m_steeringAccAdjustSwitch

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEER_ACC_Adj_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Off
   | 1 -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | DDD

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchLcdn
   :da_has_parameter:
   :derives: FOT_CSI_IN_SwitchLcdn, CB_140989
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
   | m_switchLcdn

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Forward Vehicle Start Notification > Preceding Vehicle

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | Disable -> Off
   | Enable -> On

   | Core Signal Status
   | -------------
   | if CAN Raw Value is in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | LCDN

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchAccPlus
   :da_has_parameter:
   :derives: FOT_CSI_IN_SwitchAccPlus, CB_140993
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: FUSA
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
   | m_switchAccPlus

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Adaptive Cruise Control > Mode

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | Intelligent -> pressed
   | Adaptive -> notPressed

   | Core Signal Status
   | -------------
   | if CAN Raw Value is in mapping then
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EpbStatus
   :da_has_parameter:
   :derives: FOT_CSI_IN_EpbStatus, CB_128424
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
   | m_epbStatus

   | CAN Signal Name
   | ---------------
   | ABS General Status::EPB_Status

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> normalOperation
   | 7 -> notInstall

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 7
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_BrakeTempStatus
   :da_has_parameter:
   :derives: FOT_CSI_IN_BrakeTempStatus, CB_128429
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
   | m_brakeTempStatus

   | CAN Signal Name
   | ---------------
   | ABS General Status::Brake_Temp_Status

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> normal
   | 3 -> notInstall

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 3
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TrnsCasMod
   :da_has_parameter:
   :derives: FOT_CSI_IN_TrnsCasMod, CB_405047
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
   | m_trnsCasMod

   | CAN Signal Name
   | ---------------
   | Transfer Case Status::Trns_Cas_Mod

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> 2WheelDriveHigh
   | 1 -> 4WheelDriveHighLocked
   | 2 -> 4WheelDriveLowLocked
   | 3 -> activeAllWheelDrive
   | 4 -> 4WheelDriveHighOpen
   | 5 -> 4WheelDriveLowOpen
   | 6 -> 4WDLowLockedRrDifferentialLcked
   | 0xF -> neutral

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0, 1, 2, 3, 4, 5, 6 or 0xF
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TrnsCasRng
   :da_has_parameter:
   :derives: FOT_CSI_IN_TrnsCasRng, CB_405056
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
   | m_trnsCasRng

   | CAN Signal Name
   | ---------------
   | Transfer Case Status::Trns_Cas_Rng

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> high
   | 1 -> low
   | 3 -> neutral

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0, 1 or 3
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WipingState
   :da_has_parameter:
   :derives: FOT_CSI_IN_WipingState, CB_128596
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
   | m_wipingState

   | CAN Signal Name
   | ---------------
   | BODY_CONTROL_STATUS_2::Wiping_state

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> noOperation
   | 1 -> mist
   | 2 -> low
   | 3 -> high
   | 4 -> autoWiping
   | 5 -> autoNotWiping

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0, 1, 2, 3, 4 or 5
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_GnssState
   :da_has_parameter:
   :derives: FOT_CSI_IN_GnssState, CB_269079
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
   | m_gnssState

   | CAN Signal Name
   | ---------------
   | ISA Information7::GNSS_STATE

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> notJudged
   | 1 -> noAbnormality

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SpdState
   :da_has_parameter:
   :derives: FOT_CSI_IN_SpdState, CB_269080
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
   | m_spdState

   | CAN Signal Name
   | ---------------
   | ISA Information7::SPD_STATE

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> notJudged
   | 1 -> noAbnormality

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_GState
   :da_has_parameter:
   :derives: FOT_CSI_IN_GState, CB_269081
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
   | m_gState

   | CAN Signal Name
   | ---------------
   | ISA Information7::G_STATE

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> notJudged
   | 1 -> noAbnormality

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_GyrState
   :da_has_parameter:
   :derives: FOT_CSI_IN_GyrState, CB_269082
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
   | m_gyrState

   | CAN Signal Name
   | ---------------
   | ISA Information7::GYR_STATE

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> notJudged
   | 1 -> noAbnormality

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_RdState
   :da_has_parameter:
   :derives: FOT_CSI_IN_RdState, CB_269083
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
   | m_rdState

   | CAN Signal Name
   | ---------------
   | ISA Information7::RD_STATE

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> notJudged
   | 1 -> noAbnormality

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_CpuState
   :da_has_parameter:
   :derives: FOT_CSI_IN_CpuState, CB_269084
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
   | m_cpuState

   | CAN Signal Name
   | ---------------
   | ISA Information7::CPU_STATE

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> notJudged
   | 1 -> noAbnormality

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_PnState
   :da_has_parameter:
   :derives: FOT_CSI_IN_PnState, CB_268994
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
   | m_pnState

   | CAN Signal Name
   | ---------------
   | Map Information1::PN_STATE

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> notJudged
   | 1 -> noFault

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_OverTemp
   :da_has_parameter:
   :derives: FOT_CSI_IN_OverTemp, CB_268995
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
   | m_overTemp

   | CAN Signal Name
   | ---------------
   | Map Information1::OVER_TEMP

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> normal
   | 3 -> initialValue

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 3
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Failure Monitoring

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_RrlCfAexRevEgoBrakingStatus
   :da_has_parameter:
   :derives: FOT_CSI_IN_RrlCfAexRevEgoBrakingStatus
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
   | m_rrlCfAexRevEgoBrakingStatus

   | Private CAN Signal Name
   | ---------------
   | RRL_CornerFunctions::RRL_CF_AEx_revEgoBrakingStatus

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> passive
   | 1 -> active
   | 2 -> disabled
   | 3 -> failure

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0, 1, 2 or 3
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | PFC (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_RrrCfAexRevEgoBrakingStatus
   :da_has_parameter:
   :derives: FOT_CSI_IN_RrrCfAexRevEgoBrakingStatus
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
   | m_rrrCfAexRevEgoBrakingStatus

   | Private CAN Signal Name
   | ---------------
   | RRR_CornerFunctions::RRR_CF_AEx_revEgoBrakingStatus

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> passive
   | 1 -> active
   | 2 -> disabled
   | 3 -> failure

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0, 1, 2 or 3
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | PFC (1P)
