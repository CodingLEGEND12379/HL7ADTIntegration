Processing HL7 Data – Azure Logic Apps Standard

Overview

This project implements an HL7 v2 message processing workflow using Azure Logic Apps Standard.
The workflow receives HL7 messages, decodes them, processes patient admission events (ADT A01), and returns a response data in JSON.

The solution is designed to demonstrate HL7 integration on Azure using Logic Apps, schema validation, Decoding HL7 Data to XML.

HL7 Raw file is posted from postman to the Azure logic app call back POST URL.

Integration Account has been created for this project to include HL7 Schemas which will be linked to Logic App and used by HL7 Decode action.

Once the HL7 Message is received through HTTP Trigger, Decoding of Raw data is performed which converts the message to XML.

Compose actions are performed to get the content of Message header and Body. have used this to better decrypt the content to XML of parsed data from HL7 Decode action and to directly perform xpath expressions from these compose actions.

Added condition to just check few mandatory fields like Patient ID, First Name and Last Name. If null sending an 400 invalid data response

Used compose action to build Health care JSON response.

Xpath expressions that I used to extract data for each of the field.

 messageControlId: xpath(xml(outputs('Compose_Header_Content')),'/*[local-name()=\"MSH_25_GLO_DEF\"]/*[local-name()=\"MSH\"]/*[local-name()=\"MSH.10_MessageControlId\"]/text()')?[0]"

hl7Version: xpath(xml(outputs('Compose_Header_Content')),'/*[local-name()=\"MSH_25_GLO_DEF\"]/*[local-name()=\"MSH\"]/*[local-name()=\"MSH.12_VersionId\"]/*[local-name()=\"VID_0_VersionId\"]/text()')?[0]
                  }

patientId: xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PID_PatientIdentification\"]/*[local-name()=\"PID_3_PatientIdentifierList\"]/*[local-name()=\"CX_0_IdNumber\"]/text()')?[0]

firstName: xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PID_PatientIdentification\"]/*[local-name()=\"PID_5_PatientName\"]/*[local-name()=\"XPN_1_GivenName\"]/text()')?[0]

lastName: xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PID_PatientIdentification\"]/*[local-name()=\"PID_5_PatientName\"]/*[local-name()=\"XPN_0_FamilyName\"]/*[local-name()=\"XPN_0_0_Surname\"]/text()')?[0]

dateOfBirth": if(equals(length(xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PID_PatientIdentification\"]/*[local-name()=\"PID_7_DateTimeOfBirth\"]/*[local-name()=\"TS_0_Time\"]/text()')?[0]),8),\nconcat(substring(xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PID_PatientIdentification\"]/*[local-name()=\"PID_7_DateTimeOfBirth\"]/*[local-name()=\"TS_0_Time\"]/text()')?[0],0,4), '-', \nsubstring(xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PID_PatientIdentification\"]/*[local-name()=\"PID_7_DateTimeOfBirth\"]/*[local-name()=\"TS_0_Time\"]/text()')?[0],4,2), '-',\nsubstring(xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PID_PatientIdentification\"]/*[local-name()=\"PID_7_DateTimeOfBirth\"]/*[local-name()=\"TS_0_Time\"]/text()')?[0],6,2)),'')

gender: xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PID_PatientIdentification\"]/*[local-name()=\"PID_8_AdministrativeSex\"]/text()')?[0]

phoneNumber: xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PID_PatientIdentification\"]/*[local-name()=\"PID_13_PhoneNumberHome\"]/*[local-name()=\"XTN_0_TelephoneNumber\"]/text()')?[0]

patientClass: xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PV1_PatientVisit\"]/*[local-name()=\"PV1_2_PatientClass\"]/text()')?[0]

location: concat(xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PV1_PatientVisit\"]/*[local-name()=\"PV1_3_AssignedPatientLocation\"]/*[local-name()=\"PL_0_PointOfCare\"]/text()')?[0]\n,'-',xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PV1_PatientVisit\"]/*[local-name()=\"PV1_3_AssignedPatientLocation\"]/*[local-name()=\"PL_1_Room\"]/text()')?[0],'-',\nxpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PV1_PatientVisit\"]/*[local-name()=\"PV1_3_AssignedPatientLocation\"]/*[local-name()=\"PL_1_Room\"]/text()')?[0])

 doctorId: xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PV1_PatientVisit\"]/*[local-name()=\"PV1_7_AttendingDoctor\"]/*[local-name()=\"XCN_0_IdNumber\"]/text()')?[0]

 firstName: xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PV1_PatientVisit\"]/*[local-name()=\"PV1_7_AttendingDoctor\"]/*[local-name()=\"XCN_2_GivenName\"]/text()')?[0]

lastName: xpath(xml(outputs('Compose_Message_Content')),'/*[local-name()=\"ADT_A01_25_GLO_DEF\"]/*[local-name()=\"PV1_PatientVisit\"]/*[local-name()=\"PV1_7_AttendingDoctor\"]/*[local-name()=\"XCN_1_FamilyName\"]/*[local-name()=\"XCN_1_0_Surname\"]/text()')?[0]
                    }


Added Error Handling with Try catch scopes and sending an error 500 response when it there is an error from the actions.