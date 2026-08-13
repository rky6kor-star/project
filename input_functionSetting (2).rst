Isuzu CAN Signal Mapping: FunctionSetting
=========================================

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ButtonLongSet
   :da_has_parameter:
   :derives: FOT_VGI_IN_ButtonLongSet, CB_128599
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
   | m_buttonLongSet

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEERING_MAIN_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Not Pressed
   | 1 -> Pressed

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
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ButtonLongCancel
   :da_has_parameter:
   :derives: FOT_VGI_IN_ButtonLongCancel, CB_128600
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
   | m_buttonLongCancel

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEER_CANCEL_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Not Pressed
   | 1 -> Pressed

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
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ButtonLongResume
   :da_has_parameter:
   :derives: FOT_VGI_IN_ButtonLongResume, CB_128603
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
   | m_buttonLongResume

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEER_RESUME_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Not Pressed
   | 1 -> Pressed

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
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ButtonLongTimeGap
   :da_has_parameter:
   :derives: FOT_VGI_IN_ButtonLongTimeGap, CB_128604
   :da_safety_integrity:
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: No longer present in VGI 3.1.0.
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance:
   :da_security_relevance:
   :da_status: Obsolete
   :da_verification_criteria:
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_buttonLongTimeGap

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEER_ACC_Adj_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> Not Pressed (0)
   | 1 -> Increase Gap (2)
   | 2 -> invalid (3)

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
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ButtonLongTimeGapPlus
   :da_has_parameter:
   :derives: FOT_VGI_IN_ButtonLongTimeGapPlus, CB_128604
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
   | m_buttonLongTimeGapPlus

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEER_ACC_Adj_Switch

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> notPressed (0)
   | 1 -> pressed (1)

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
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ButtonLongSetSpeedPlus
   :da_has_parameter:
   :derives: FOT_VGI_IN_ButtonLongSetSpeedPlus, CB_128601, CB_128602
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
   | m_buttonLongSetSpeedPlus

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEER_SETorPLUS_Sw

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0:Switch off -> notPressed (0)
   | 1:Switch on -> pressed (1)
   | 3:not available  -> notPressed (0)

   | Core Signal Status
   | -------------
   | if CAN Raw Value != 2
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_ButtonLongSetSpeedMinus
   :da_has_parameter:
   :derives: FOT_VGI_IN_ButtonLongSetSpeedMinus, CB_128601, CB_128602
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
   | m_buttonLongSetSpeedMinus

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::STEE_SETorMINUS_Sw

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0:Switch off -> notPressed (0)
   | 1:Switch on -> pressed (1)
   | 3:not available  -> notPressed (0)

   | Core Signal Status
   | -------------
   | if CAN Raw Value != 2
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | ACC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchAccPlusSla
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchAccPlusSla, CB_140993
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: QM
   :da_security_relevance: No
   :da_status: Submitted
   :da_status: Agreed
   :da_verification_criteria: Set Network Signal to a valid value (see Core Signal Status) and one non-valid state and observe the output signal on the NetComGateway. Confirm that the value and status at the NetComGateway match the mapping required.
   :da_ticket:
   :da_cfr_index: low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_switchAccPlusSla

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Adaptive Cruise Control > Adjust to Speed Limit

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | Disable -> notPressed
   | Enable -> pressed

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
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchAccPlusCsa
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchAccPlusCsa, CB_140993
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
   | m_switchAccPlusCsa

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Adaptive Cruise Control > Adjust to Route Ahead

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | Disable -> notPressed
   | Enable -> pressed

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
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchTlaTlsi
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchTlaTlsi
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
   | m_switchTlaTlsi

   | CAN Signal Name
   | ---------------
   | N/A

   | Core Signal Value
   | ------------
   | CSV = 0

   | Core Signal Status
   | -------------
   | m_state = notApplicable

   | Users
   | -----
   | TLA

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchRsfSls
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchRsfSls, CB_140990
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
   :da_ticket: ETISZ-6321
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_switchRsfSls

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Traffic Sign Recognition > Traffic Sign Display

   | Core Signal Value
   | ------------
   | CAN Raw Value (Traffic Sign Display) -> Core Signal Value
   | 1:Enable -> 1:Enabled
   | 2:Disable -> 0:Disabled
   | Other values -> Failure

   | Core Signal Status
   | -------------
   | m_state = notApplicable

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchRsfOtr
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchRsfOtr, CB_140990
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
   :da_ticket: ETISZ-6321
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_switchRsfOtr

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Traffic Sign Recognition > Traffic Sign Display

   | Core Signal Value
   | ------------
   | CAN Raw Value (Traffic Sign Display) -> Core Signal Value
   | 1:Enable  -> 1:Enabled
   | 2:Disable -> 0:Disabled
   | Other values -> Failure

   | Core Signal Status
   | -------------
   | m_state = notApplicable

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchRsfTsi
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchRsfTsi, CB_140990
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
   :da_ticket: ETISZ-6321
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_switchRsfTsi

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Traffic Sign Recognition > Traffic Sign Display

   | Core Signal Value
   | ------------
   | CAN Raw Value (Traffic Sign Display) -> Core Signal Value
   | 1:Enable  -> 1:Enabled
   | 2:Disable -> 0:Disabled
   | Other values -> Failure

   | Core Signal Status
   | -------------
   | m_state = notApplicable

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchRsfWdw
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchRsfWdw, CB_140990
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
   :da_ticket: ETISZ-6321
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_switchRsfWdw

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Traffic Sign Recognition > Traffic Sign Display

   | Core Signal Value
   | ------------
   | CAN Raw Value (Traffic Sign Display) -> Core Signal Value
   | 1:Enable  -> 1:Enabled
   | 2:Disable -> 0:Disabled
   | Other values -> Failure

   | Core Signal Status
   | -------------
   | m_state = notApplicable

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchRsfOverSpeedWarnMode
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchRsfOverSpeedWarnMode, CB_140990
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
   :da_ticket: ETISZ-6321
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_switchRsfOverSpeedWarnMode

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Traffic Sign Recognition > Speed Warning

   | Core Signal Value
   | ------------
   | CAN Raw Value (Speed Warning) -> Core Signal Value
   | 1: Visual&Audible -> 0x2: Visual and acoustic cascaded
   | 2: Visual Only -> 0x1: Visual only
   | 3: OFF -> 0x0: None
   | Other values -> Failure

   | Core Signal Status
   | -------------
   | m_state = notApplicable

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchRsfOverSpeedOffset
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchRsfOverSpeedOffset, CB_140990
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
   :da_ticket: ETISZ-6321
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_switchRsfOverSpeedOffset

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Traffic Sign Recognition > Warning Threshold

   | Core Signal Value
   | ------------
   | If displayed speed unit (VSO: Digital_speed_meter_unit) == KMH:
   | 1 : 0km/h(0mph) -> 0
   | 2 : 2km/h(1mph) -> 2
   | 3 : 4km/h(2mph) -> 4
   | 4 : 6km/h(3mph) -> 6
   | 5 : 8km/h(4mph) -> 8
   | 6 : 10km/h(5mph) -> 10
   | If  displayed speed unit (VSO: Digital_speed_meter_unit) == MPH:
   | 1 : 0km/h(0mph) -> 0
   | 2 : 2km/h(1mph) -> 1
   | 3 : 4km/h(2mph) -> 2
   | 4 : 6km/h(3mph) -> 3
   | 5 : 8km/h(4mph) -> 4
   | 6 : 10km/h(5mph) -> 5

   | Core Signal Status
   | -------------
   | m_state = notApplicable

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchRsfSpdLimitChangeNotificationMode
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchRsfSpdLimitChangeNotificationMode, CB_140990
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
   :da_ticket: ETISZ-6321
   :da_cfr_index: Low
   :da_change_id:
   :relates:
   :da_variation_point:

   | Core Signal Name
   | ------------
   | m_switchRsfSpdLimitChangeNotificationMode

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Traffic Sign Recognition > Speed Limit Change Notification

   | Core Signal Value
   | ------------
   | CAN Raw Value (Speed Limit Change Notification) -> Core Signal Value
   | 1:Enable  -> 1:notificationActive
   | 2:Disable -> 0:notificationInactive
   | Other values -> Failure

   | Core Signal Status
   | -------------
   | m_state = notApplicable

   | Users
   | -----
   | RSF

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchLsa
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchLsa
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
   | m_switchLsa

   | CAN Signal Name
   | ---------------
   | N/A

   | Core Signal Value
   | ------------
   | CSV = 0

   | Core Signal Status
   | -------------
   | m_state = notApplicable

   | Users
   | -----
   | LSA

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchDrivingMode
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchDrivingMode, CB_140993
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
   | m_switchDrivingMode

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Adaptive Cruise Control > Acceleration Setting

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 1 -> dynamic
   | 2 -> normal
   | 3 -> comfort

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | ACC, LSS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchTrafficFlowType
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchTrafficFlowType
   :da_safety_integrity: QM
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
   | m_switchTrafficFlowType

   | CAN Signal Name
   | ---------------
   | N/A

   | Core Signal Value
   | ------------
   | CSV = 0

   | Core Signal Status
   | -------------
   | m_state = notApplicable

   | Users
   | -----
   | -

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchElk
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchElk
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
   | m_switchElk

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Lane Support > Emergency Lane keeping

   | Core Signal Value
   | ------------
   | -

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | LSS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchLks
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchLks, CB_405267
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: REQ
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
   | m_switchLks

   | CAN Signal Name
   | ---------------
   | BCM_ES_1::Steering_LKAS_Switch

   | Core Signal Value
   | ------------
   | Once a short press (< 2 seconds) of Steering_LKAS_Switch==1 has been detected,
   | set m_switchLks to Switch::enableRequest for a duration of 100ms.
   | Else set m_switchLks to Switch::noRequest.


   | Core Signal Status
   | -------------
   | if CAN Raw Value == 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | LKS, ALC

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchLdw
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchLdw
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
   | m_switchLdw

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Lane Departure Warning > Mode
   | RS00_User_Customizable_Menu_Setting_ADAS > Lane Support > Lane Departure Prevention

   | Core Signal Value
   | ------------
   | -

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | LSS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchRdp
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchRdp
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
   | m_switchRdp

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Lane Support > Lane Departure Prevention

   | Core Signal Value
   | ------------
   | -

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | LSS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchLdwWarnMode
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchLdwWarnMode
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
   | m_switchLdwWarnMode

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Lane Support > Warning Options

   | Core Signal Value
   | ------------
   | Menu -> VGI
   | Vibration -> hapticOnly
   | Audible -> acousticOnly

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | LSS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchLssSensitivity
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchLssSensitivity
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
   | m_switchLssSensitivity

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Lane Support > Warning sensitivity

   | Core Signal Value
   | ------------
   | Menu -> VGI
   | Far -> high
   | Normal -> mid
   | Near -> low

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | LSS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_SwitchLssFactoryReset
   :da_has_parameter:
   :derives: FOT_VGI_IN_SwitchLssFactoryReset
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
   | m_switchLssFactoryReset

   | CAN Signal Name
   | ---------------
   | RS00_User_Customizable_Menu_Setting_ADAS > Lane assist Reset > Reset

   | Core Signal Value
   | ------------
   | Menu -> VGI
   | Enable -> pressed
   | Disable -> notPressed

   | Core Signal Status
   | -------------
   | m_state = valid

   | Users
   | -----
   | LSS

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AexRevEgoBrakeRequestRearLeft
   :da_has_parameter:
   :derives: FOT_VGI_IN_AexRevEgoBrakeRequestRearLeft
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: SOTIF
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
   | m_aexRevEgoBrakeRequestRearLeft

   | CAN Signal Name
   | ---------------
   | RRL_CornerFunctions::RRL_CF_AEx_revEgo_BrakeRequest

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> noBrake
   | 1 -> brake

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Radar Proxy

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AexRevEgoBrakeRequestRearRight
   :da_has_parameter:
   :derives: FOT_VGI_IN_AexRevEgoBrakeRequestRearRight
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: SOTIF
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
   | m_aexRevEgoBrakeRequestRearRight

   | CAN Signal Name
   | ---------------
   | RRR_CornerFunctions::RRR_CF_AEx_revEgo_BrakeRequest

   | Core Signal Value
   | ------------
   | CAN Raw Value -> Core Signal Value
   | 0 -> noBrake
   | 1 -> brake

   | Core Signal Status
   | -------------
   | if CAN Raw Value is 0 or 1
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Radar Proxy

.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AexRevEgoTargetDecRearLeft
   :da_has_parameter:
   :derives: FOT_VGI_IN_AexRevEgoTargetDecRearLeft
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: SOTIF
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
   | m_aexRevEgoTargetDecRearLeft

   | CAN Signal Name
   | ---------------
   | RRL_CornerFunctions::RRL_CF_AEx_revEgo_TargetDec

   | Core Signal Value
   | ------------
   | if CAN Raw Value >= 0 and CAN Raw Value <= 31
   | CSV = CAN Raw Value * 0.5

   | Core Signal Status
   | -------------
   | if CAN Raw Value >= 0 and CAN Raw Value <= 31
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Radar Proxy


.. req-sw:: [[copy("id")]]
   :id: REQ_SW_CPJ_ISUZU_COM_MAPPING_AexRevEgoTargetDecRearRight
   :da_has_parameter:
   :derives: FOT_VGI_IN_AexRevEgoTargetDecRearRight
   :da_safety_integrity: QM
   :contained_id:
   :da_test_platform: BSW_HoL
   :da_cfr_comment:
   :da_general_comment: N/A
   :da_req_category: req
   :da_safety_comment:
   :da_safety_relevance: SOTIF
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
   | m_aexRevEgoTargetDecRearRight

   | CAN Signal Name
   | ---------------
   | RRR_CornerFunctions::RRR_CF_AEx_revEgo_TargetDec

   | Core Signal Value
   | ------------
   | if CAN Raw Value >= 0 and CAN Raw Value <= 31
   | CSV = CAN Raw Value * 0.5

   | Core Signal Status
   | -------------
   | if CAN Raw Value >= 0 and CAN Raw Value <= 31
   | m_state = valid
   | else
   | m_state = senderError

   | Users
   | -----
   | Radar Proxy
