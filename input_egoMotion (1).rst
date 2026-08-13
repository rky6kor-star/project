Isuzu CAN Signal Mapping: EgoMotion
===================================

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ImuAx
   :da_has_parameter:
   :derives: FOT_VGI_IN_ImuAx, CB_859267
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
   | m_imuAx

   | CAN Signal Name
   | ---------------
   | ABS_VC2::Longitudinal_Acceleration

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xF800
   | CSV = (CAN Raw Value * 9.765625E-4) + (-31.0)

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xF800
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS, ACC
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ImuAy
   :da_has_parameter:
   :derives: FOT_VGI_IN_ImuAy, CB_859268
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
   | m_imuAy

   | CAN Signal Name
   | ---------------
   | ABS_VC2::Lateral_Acceleration

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0x1000
   | CSV = (CAN Raw Value * 0.015625) + (-32.0)

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0x1000
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS, LSA
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ImuYawRate
   :da_has_parameter:
   :derives: FOT_VGI_IN_ImuYawRate, CB_859269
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
   | m_imuYawRate

   | CAN Signal Name
   | ---------------
   | ABS_VC2::Vcl_Dynmc_YawRate

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0x1000
   | CSV = (CAN Raw Value * 9.765625E-4) + (-2.0)

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0x1000
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS, LSA, TLA
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AbsIntervention
   :da_has_parameter:
   :derives: FOT_VGI_IN_AbsIntervention, CB_859296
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
   | m_absIntervention

   | CAN Signal Name
   | ---------------
   | ABS_GS_3::ABS_Active,
   | ABS_GS_3::ABS_Status

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value (CAN signal to be used ABS_GS_3::ABS_Active)
   | ABS_NotActive (0) -> StabilityControllerIntervention::inactive
   | ABS_Active (1) -> StabilityControllerIntervention::active

   | Core Signal Status
   | -------------
   | if ABS_GS_3::ABS_Status == NormalOperation (0)
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Long, EMS, ALC, LSS, LKS, ACC, LSA
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TcsIntervention
   :da_has_parameter:
   :derives: FOT_VGI_IN_TcsIntervention, CB_859302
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
   | m_tcsIntervention

   | CAN Signal Name
   | ---------------
   | ABS_GS_3::TCS_Active,
   | ABS_GS_3::TCS_Status

   | Core Signal Value
   | ------------
   | CAN Raw Value (ABS_GS_3::TCS_Active) -> Core Signal Value
   | TCS_NotActive (0) -> StabilityControllerIntervention::inactive
   | TCS_Active (Engine) (1) -> StabilityControllerIntervention::active
   | TCS_Active (Brake) (2) -> StabilityControllerIntervention::active
   | Not Install (3) -> StabilityControllerIntervention::inactive

   | Core Signal Status
   | -------------
   | if ABS_GS_3::TCS_Status != Failure (1)
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | MCAM Long, EMS, ALC, LSS, LKS, ACC
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EscIntervention
   :da_has_parameter:
   :derives: FOT_VGI_IN_EscIntervention, CB_859299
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
   | m_escIntervention

   | CAN Signal Name
   | ---------------
   | ABS_GS_3::ESC_Active,
   | ABS_GS_3::ESC_Status

   | Core Signal Value
   | ------------
   | CAN Raw Value (ABS_GS_3::ESC_Active)-> Core Signal Value
   | ESC_NotActive (0) -> StabilityControllerIntervention::inactive
   | ESC_Active (Understeer) (1) -> StabilityControllerIntervention::active
   | ESC_Active (Oversteer) (2) -> StabilityControllerIntervention::active
   | Not Install (3) -> StabilityControllerIntervention::inactive

   | Core Signal Status
   | -------------
   | if (ABS_GS_3::ESC_Status != Temporarily Inhibited (1) AND ABS_GS_3::ESC_Status != Permanently Failed (2))
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS, ALC, LSS, LKS, ACC
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_TcsState
   :da_has_parameter:
   :derives: FOT_VGI_IN_TcsState, CB_859309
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
   | m_tcsState

   | CAN Signal Name
   | ---------------
   | ABS_GS_3::TCS_Status

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | NormalOperation (0) -> StabilityControllerState::enabled
   | Failure (1) -> StabilityControllerState::disabled
   | Driver Disabled (2) -> StabilityControllerState::disabled
   | Not Install (3) -> StabilityControllerState::disabled

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 3
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS, ALC, LSS, LKS, ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_EscState
   :da_has_parameter:
   :derives: FOT_VGI_IN_EscState, CB_859300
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
   | m_escState

   | CAN Signal Name
   | ---------------
   | ABS_GS_3::ESC_Status

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | NormalOperation (0) -> StabilityControllerState::enabled
   | Temporarily Inhibited (1) -> StabilityControllerState::disabled
   | Permanently Failed (2) -> StabilityControllerState::disabled
   | Driver Disabled (5) -> StabilityControllerState::disabled
   | Not Install (15) -> StabilityControllerState::disabled

   | Core Signal Status
   | -------------
   | if CAN Raw Value == 0 OR CAN Raw Value == 1 OR CAN Raw Value == 2 OR CAN Raw Value == 5 OR CAN Raw Value == 15
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS, ALC, LSS, LKS, AEx, ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelVelocityFrontLeft
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelVelocityFrontLeft, CB_859240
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
   | m_wheelVelocityFrontLeft

   | CAN Signal Name
   | ---------------
   | ABS_WS2::Wheel_Speed_FrontLeft

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFAFF
   | CSV = ((CAN Raw Value * 0.00390625) / 3.6) * (Wheel Radius from ESP / Wheel Radius - Front)

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFAFF
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS, TLA

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelVelocityFrontRight
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelVelocityFrontRight, CB_859241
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
   | m_wheelVelocityFrontRight

   | CAN Signal Name
   | ---------------
   | ABS_WS2::Wheel_Speed_FrontRight

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFAFF
   | CSV = ((CAN Raw Value * 0.00390625) / 3.6) * (Wheel Radius from ESP / Wheel Radius - Front)

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFAFF
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS, TLA

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelVelocityRearLeft
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelVelocityRearLeft, CB_859247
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
   | m_wheelVelocityRearLeft

   | CAN Signal Name
   | ---------------
   | ABS_WS3::Wheel_Speed_RearLeft

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFAFF
   | CSV = ((CAN Raw Value * 0.00390625) / 3.6) * (Wheel Radius from ESP / Wheel Radius - Rear)

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFAFF
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS
   | MCAM Long
   | TLA

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelVelocityRearRight
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelVelocityRearRight, CB_859248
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
   | m_wheelVelocityRearRight

   | CAN Signal Name
   | ---------------
   | ABS_WS3::Wheel_Speed_RearRight

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFAFF
   | CSV = ((CAN Raw Value * 0.00390625) / 3.6) * (Wheel Radius from ESP / Wheel Radius - Rear)

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFAFF
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS
   | MCAM Long
   | TLA

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelAngularVelocityFrontLeft
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelAngularVelocityFrontLeft, CB_859240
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
   | m_wheelAngularVelocityFrontLeft

   | CAN Signal Name
   | ---------------
   | ABS_WS2::Wheel_Speed_FrontLeft

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFAFF
   | CSV = ((CAN Raw Value * 0.00390625) / 3.6) / Wheel Radius from ESP

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFAFF
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelAngularVelocityFrontRight
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelAngularVelocityFrontRight, CB_859241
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
   | m_wheelAngularVelocityFrontRight

   | CAN Signal Name
   | ---------------
   | ABS_WS2::Wheel_Speed_FrontRight

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFAFF
   | CSV = ((CAN Raw Value * 0.00390625) / 3.6) / Wheel Radius from ESP

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFAFF
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelAngularVelocityRearLeft
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelAngularVelocityRearLeft, CB_859247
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
   | m_wheelAngularVelocityRearLeft

   | CAN Signal Name
   | ---------------
   | ABS_WS3::Wheel_Speed_RearLeft

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFAFF
   | CSV = ((CAN Raw Value * 0.00390625) / 3.6) / Wheel Radius from ESP

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFAFF
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelAngularVelocityRearRight
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelAngularVelocityRearRight, CB_859248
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
   | m_wheelAngularVelocityRearRight

   | CAN Signal Name
   | ---------------
   | ABS_WS3::Wheel_Speed_RearRight

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFAFF
   | CSV = ((CAN Raw Value * 0.00390625) / 3.6) / Wheel Radius from ESP

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFAFF
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelTickCountFrontLeft
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelTickCountFrontLeft, CB_128461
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_wheelTickCountFrontLeft

   | CAN Signal Name
   | ---------------
   | ABS_WSPIF::Wheel_Spd_Pls_Count_FrLeft

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFA
   | CSV = CAN Raw Value

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFA
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelTickCountFrontRight
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelTickCountFrontRight, CB_128463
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_wheelTickCountFrontRight

   | CAN Signal Name
   | ---------------
   | ABS_WSPIF::Wheel_Spd_Pls_Count_FrRight

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFA
   | CSV = CAN Raw Value

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFA
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelTickCountRearLeft
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelTickCountRearLeft, CB_128466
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_wheelTickCountRearLeft

   | CAN Signal Name
   | ---------------
   | ABS_WSPIR::Wheel_Spd_Pls_Count_RrLeft

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFA
   | CSV = CAN Raw Value

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFA
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelTickCountRearRight
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelTickCountRearRight, CB_128468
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_wheelTickCountRearRight

   | CAN Signal Name
   | ---------------
   | ABS_WSPIR::Wheel_Spd_Pls_Count_RrRight

   | Core Signal Value
   | ------------
   | if CAN Raw Value <= 0xFA
   | CSV = CAN Raw Value

   | Core Signal Status
   | -------------
   | if CAN Raw Value <= 0xFA
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelRotationDirectionFrontLeft
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelRotationDirectionFrontLeft, CB_859270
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_wheelRotationDirectionFrontLeft

   | CAN Signal Name
   | ---------------
   | Tbd. Temporary DDE provides internal logic for now.

   | Core Signal Value
   | ------------
   | -

   | Core Signal Status
   | -------------
   | -

   | Users
   | -----
   | EMS
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelRotationDirectionFrontRight
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelRotationDirectionFrontRight, CB_859270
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_wheelRotationDirectionFrontRight

   | CAN Signal Name
   | ---------------
   | Tbd. Temporary DDE provides internal logic for now.

   | Core Signal Value
   | ------------
   | -

   | Core Signal Status
   | -------------
   | -

   | Users
   | -----
   | EMS
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelRotationDirectionRearLeft
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelRotationDirectionRearLeft, CB_859270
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_wheelRotationDirectionRearLeft

   | CAN Signal Name
   | ---------------
   | Tbd. Temporary DDE provides internal logic for now.

   | Core Signal Value
   | ------------
   | -

   | Core Signal Status
   | -------------
   | -

   | Users
   | -----
   | EMS
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelRotationDirectionRearRight
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelRotationDirectionRearRight, CB_859270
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_wheelRotationDirectionRearRight

   | CAN Signal Name
   | ---------------
   | Tbd. Temporary DDE provides internal logic for now.

   | Core Signal Value
   | ------------
   | -

   | Core Signal Status
   | -------------
   | -

   | Users
   | -----
   | EMS
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SteeringWheelAngle
   :da_has_parameter:
   :derives: FOT_VGI_IN_SteeringWheelAngle, CB_128396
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_steeringWheelAngle

   | CAN Signal Name
   | ---------------
   | SAS_ASAG::Steering_Wheel_Absolute_Angle

   | Core Signal Value
   | ------------
   | if CAN Raw Value >= 0x349E AND CAN Raw Value <= 0xC662
   | CSV = (CAN Raw Value * 9.765625E-4) + (-31.375)

   | Core Signal Status
   | -------------
   | if CAN Raw Value >= 0x349E AND CAN Raw Value <= 0xC662
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS, LSS, LKS, DDD
   | VME (1P), MP (1P), USSPER (1P)



.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_RoadWheelAngleFront
   :da_has_parameter:
   :derives: FOT_VGI_IN_RoadWheelAngleFront, CB_128970, CB_128396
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_roadWheelAngleFront

   | CAN Signal Name
   | ---------------
   | EPS_REQ_3::EPS_Angle (for variants with EPS)
   | SAS_ASAG::Steering_Wheel_Absolute_Angle (for variants with HPS)

   | Core Signal Value
   | ------------
   | For EPS variants:
   | if CAN Raw Value <= 0xFB00
   | CSV = ((CAN Raw Value * 9.765625E-4) + (-31.375)) / steering gear ratio (for variants with EPS)
   | Note: Ensure consistent unit when using lookup table for steering gear ratio.
   |
   | For HPS variants:
   | if CAN Raw Value >= 0x349E AND CAN Raw Value <= 0xC662
   | CSV = ((CAN Raw Value * 9.765625E-4) + (-31.375)) / steering gear ratio (for variants with HPS)
   | Note: Ensure consistent unit when using lookup table for steering gear ratio.

   | Core Signal Status
   | -------------
   | For EPS variants:
   | if CAN Raw Value <= 0xFB00
   | m_state = valid
   | else
   | m_state = senderError
   |
   | For HPS variants:
   | if CAN Raw Value >= 0x349E AND CAN Raw Value <= 0xC662
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS
   | VME (1P)

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_RoadWheelAngleRear
   :da_has_parameter:
   :derives: FOT_VGI_IN_RoadWheelAngleRear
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_roadWheelAngleRear

   | CAN Signal Name
   | ---------------
   | N/A

   | Core Signal Value
   | ------------
   | CSV = 0

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | EMS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_DriveTrainConfig
   :da_has_parameter:
   :derives: FOT_VGI_IN_DriveTrainConfig, CB_405047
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_driveTrainConfig

   | CAN Signal Name
   | ---------------
   | TCS::Trns_Case_Mod

   | Core Signal Value
   | ------------
   | If CAN Raw Value = 0, CSV = DriveTrainConfig::rearWheelDrive
   | Else if 0 < CAN Raw Value AND CAN Raw Value <= 6, CSV = DriveTrainConfig::allWheelDrive
   | Else Keep previous value

   | Core Signal Status
   | -------------
   | if CAN Raw Value <=6
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | EMS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ImuTimestampReception
   :da_has_parameter:
   :derives: FOT_VGI_IN_ImuTimestampReception, CB_859267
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_imuTimestampReception

   | CAN Signal Name
   | ---------------
   | Value derived from reception time of ABS_VC2::Longitudinal_Acceleration

   | Core Signal Value
   | ------------
   | ECU local reception time

   | Core Signal Status
   | -------------
   | -

   | Users
   | -----
   | EMS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_WheelTimestampReception
   :da_has_parameter:
   :derives: FOT_VGI_IN_WheelTimestampReception, CB_859240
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
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_wheelTimestampReception

   | CAN Signal Name
   | ---------------
   | Value derived from reception time of ABS_WS2::Wheel_Speed_FrontLeft
   | Core Signal Value
   | ------------
   | ECU local reception time

   | Core Signal Status
   | -------------
   | -

   | Users
   | -----
   | EMS
