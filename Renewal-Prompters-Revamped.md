## Get all Orders that are due for renewals
***
* Endpoint: /api/renewal/prompters
* Method: GET
* Query:
```
{isCompletedOrder: true, filterOrderByBranch: true, uncontactedRenewalPrompters: true, orderHasAtMostTwoPaymentsLeft: true, rollUp: true or false }
```
* Response:
```
    {
    "status": "success",
    "data": {
        "current_page": 1,
        "data": [
            {
                "id": 44,
                "order_number": "AT5F27F9B15F",
                "product_id": 3,
                "product": {
                    "id": 3,
                    "name": "Reanmed",
                    "brand": "Itel",
                    "category": "Freezers",
                    "retail_price": "25000.5",
                    "img_url": null,
                    "feature": "Apple98 dsa sssss",
                    "product_type": "Trssss",
                    "is_active": 1,
                    "user": "ibeanu hillary Arinze",
                    "created_at": "2020-07-15 07:55:41"
                },
                "repayment_duration": "twelve_months",
                "repayment_cycle": "custom",
                "customer_id": 51,
                "customer_name": "YEMISI AYO-OMOLE",
                "customer_phone": "08034539715",
                "business_type": "Altara Credit Products",
                "status": "Pending",
                "branch": "Dugbe",
                "product_price": 5000,
                "down_payment": 5000,
                "repayment": 98.1,
                "custom_date": 31,
                "amortization": [
                    {
                        "id": 214,
                        "new_order_id": 44,
                        "expected_payment_date": "2020-08-31",
                        "actual_payment_date": "2020-07-11",
                        "expected_amount": 0,
                        "actual_amount": 3800,
                        "created_at": "2020-08-03 11:49:05",
                        "updated_at": "2020-08-03 11:49:05"
                    },
                    {
                        "id": 215,
                        "new_order_id": 44,
                        "expected_payment_date": "2020-10-26",
                        "actual_payment_date": null,
                        "expected_amount": 0,
                        "actual_amount": 0,
                        "created_at": "2020-08-03 11:49:05",
                        "updated_at": "2020-08-03 11:49:05"
                    }
                ],
                "notifications": [
                    {
                        "id": "1e9485c6-1149-4742-8cf3-debf650697c6",
                        "type": "App\\Notifications\\CallReminder",
                        "notifiable_type": "App\\NewOrder",
                        "notifiable_id": 44,
                        "data": {
                            "type": "second_call",
                            "feedback": "This is your second_call",
                            "status": "called"
                        },
                        "read_at": null,
                        "created_at": "2020-11-01 15:20:16",
                        "updated_at": "2020-11-01 15:20:16"
                    },
                ]
            }
        ],
        "first_page_url": "http://localhost:7070/api/repayment_reminder?page=1",
        "from": 1,
        "last_page": 1,
        "last_page_url": "http://localhost:7070/api/repayment_reminder?page=1",
        "next_page_url": null,
        "path": "http://localhost:7070/api/repayment_reminder",
        "per_page": 15,
        "prev_page_url": null,
        "to": 1,
        "total": 1
    },
    "message": "Completed orders and renewal prompter stats retrieved successfully"
}
}
```


## Get all Orders that are due for renewals and has a status 
***
* Endpoint: /api/renewal/prompters
* Method: GET
* QUERY
```
{ filterOrderByBranch: true,  renewalPrompterStatus: interested }
```
* Response:
```
    {
    "status": "success",
    "data": {
        "renewal_prompters": {
            "current_page": 1,
            "data": [
                {
                    "id": 5,
                    "order_number": "AT602D4A40D8",
                    "product_id": 89,
                    "product": {
                        "id": 89,
                        "name": "Itel P36-1gb",
                        "brand": "Polystar",
                        "category": "Freezers",
                        "retail_price": "33500",
                        "img_url": null,
                        "feature": "",
                        "product_type": "Trssss",
                        "is_active": 1,
                        "user": "Admin",
                        "inventories": {},
                        "created_at": "2021-02-12 15:17:34"
                    },
                    "product_name": "Itel P36-1gb",
                    "serial_number": null,
                    "repayment_duration": "six_months",
                    "repayment_cycle": "bi_monthly",
                    "customer_id": 19677,
                    "customer_name": "Abass Muyideen",
                    "customer_phone": "08074452561",
                    "customer_email": "abassmuy@gmail.com",
                    "business_type": "Altara Credit Products",
                    "status": "Completed",
                    "branch": "Challenge",
                    "product_price": 55394.3,
                    "down_payment": 11000,
                    "repayment": 44394.3,
                    "discount": [],
                    "single_repayment": 3600,
                    "custom_date": null,
                    "amortization": [
                        {
                            "id": 13,
                            "new_order_id": 5,
                            "expected_payment_date": "2021-03-03",
                            "actual_payment_date": "2021-03-02",
                            "expected_amount": 3600,
                            "actual_amount": 3600,
                            "created_at": "2021-02-17 16:54:25",
                            "updated_at": "2021-03-02 15:29:56"
                        },
                        {
                            "id": 14,
                            "new_order_id": 5,
                            "expected_payment_date": "2021-03-17",
                            "actual_payment_date": "2021-03-10",
                            "expected_amount": 3600,
                            "actual_amount": 3600,
                            "created_at": "2021-02-17 16:54:25",
                            "updated_at": "2021-03-10 16:25:59"
                        },
                        {
                            "id": 15,
                            "new_order_id": 5,
                            "expected_payment_date": "2021-03-31",
                            "actual_payment_date": "2021-03-18",
                            "expected_amount": 3600,
                            "actual_amount": 3600,
                            "created_at": "2021-02-17 16:54:25",
                            "updated_at": "2021-03-18 10:39:57"
                        },
                        {
                            "id": 16,
                            "new_order_id": 5,
                            "expected_payment_date": "2021-04-14",
                            "actual_payment_date": "2021-03-24",
                            "expected_amount": 3600,
                            "actual_amount": 3600,
                            "created_at": "2021-02-17 16:54:25",
                            "updated_at": "2021-03-24 14:28:05"
                        },
                        {
                            "id": 17,
                            "new_order_id": 5,
                            "expected_payment_date": "2021-04-28",
                            "actual_payment_date": "2021-04-07",
                            "expected_amount": 3600,
                            "actual_amount": 3600,
                            "created_at": "2021-02-17 16:54:25",
                            "updated_at": "2021-04-07 16:11:02"
                        },
                        {
                            "id": 18,
                            "new_order_id": 5,
                            "expected_payment_date": "2021-05-12",
                            "actual_payment_date": "2021-04-15",
                            "expected_amount": 3600,
                            "actual_amount": 3600,
                            "created_at": "2021-02-17 16:54:25",
                            "updated_at": "2021-04-15 16:15:26"
                        },
                        {
                            "id": 19,
                            "new_order_id": 5,
                            "expected_payment_date": "2021-05-26",
                            "actual_payment_date": "2021-04-28",
                            "expected_amount": 3600,
                            "actual_amount": 3600,
                            "created_at": "2021-02-17 16:54:25",
                            "updated_at": "2021-04-28 14:02:00"
                        },
                        {
                            "id": 20,
                            "new_order_id": 5,
                            "expected_payment_date": "2021-06-09",
                            "actual_payment_date": "2021-06-03",
                            "expected_amount": 3600,
                            "actual_amount": 3600,
                            "created_at": "2021-02-17 16:54:25",
                            "updated_at": "2021-06-03 15:12:39"
                        },
                        {
                            "id": 21,
                            "new_order_id": 5,
                            "expected_payment_date": "2021-06-23",
                            "actual_payment_date": "2021-06-16",
                            "expected_amount": 3600,
                            "actual_amount": 3600,
                            "created_at": "2021-02-17 16:54:25",
                            "updated_at": "2021-06-16 15:37:58"
                        },
                        {
                            "id": 22,
                            "new_order_id": 5,
                            "expected_payment_date": "2021-07-07",
                            "actual_payment_date": "2021-07-01",
                            "expected_amount": 3600,
                            "actual_amount": 3600,
                            "created_at": "2021-02-17 16:54:25",
                            "updated_at": "2021-07-01 16:29:32"
                        },
                        {
                            "id": 23,
                            "new_order_id": 5,
                            "expected_payment_date": "2021-07-21",
                            "actual_payment_date": "2021-07-29",
                            "expected_amount": 3600,
                            "actual_amount": 1800,
                            "created_at": "2021-02-17 16:54:25",
                            "updated_at": "2021-07-29 13:46:42"
                        },
                        {
                            "id": 24,
                            "new_order_id": 5,
                            "expected_payment_date": "2021-08-04",
                            "actual_payment_date": "2021-07-29",
                            "expected_amount": 3600,
                            "actual_amount": 1800,
                            "created_at": "2021-02-17 16:54:25",
                            "updated_at": "2021-07-29 13:46:54"
                        }
                    ],
                    "notifications": [],
                    "order_payment_method": null,
                    "customer": {
                        "id": 19677,
                        "employee_name": "Olaleye Olalekan Rotimi",
                        "user_id": 161,
                        "managed_by": null,
                        "employee_id": "AC/C/168/19",
                        "date_of_registration": "2020-07-11",
                        "branch_id": 2,
                        "first_name": "Abass",
                        "middle_name": "Abass.",
                        "last_name": "Muyideen",
                        "add_nbstop": "odo oba",
                        "add_street": "ori aje",
                        "area_address": "odo oba",
                        "add_houseno": "s7/218",
                        "add_addinfo_description": "ibadan",
                        "city": "ibadan",
                        "state": "Oyo",
                        "telephone": "08074452561",
                        "email": "abassmuy@gmail.com",
                        "gender": "male",
                        "date_of_birth": "1984-08-05T23:00:00.000Z",
                        "civil_status": "married",
                        "occupation": "Manufacturing laborer",
                        "year_together": 10,
                        "type_of_home": "rented",
                        "no_of_rooms": "more than Two room",
                        "duration_of_residence": 7,
                        "people_in_household": 4,
                        "number_of_work": 3,
                        "depend_on_you": 2,
                        "number_of_children": 2,
                        "level_of_education": "secondary",
                        "visit_hour_from": "07:21",
                        "visit_hour_to": "19:00",
                        "loan_from_institution": "no",
                        "loan_amount": null,
                        "did_you_pay_back": null,
                        "employment_status": "formal",
                        "working_individual_Phone_number": "08074452561",
                        "name_of_company_or_business": "Eagle flour",
                        "cadd_nbstop": "toll gate",
                        "cadd_addinfo": "ibadan",
                        "company_city": "ibadan",
                        "company_state": "Oyo",
                        "company_telno": "08074452561",
                        "receive_income_means": null,
                        "post_in_company": null,
                        "days_of_work": "Monday Tuesday Wednesday Thursday Friday monday thursday tuesday friday wednesday",
                        "market_name": "toll gate",
                        "bank_account": "Yes",
                        "monthly_gains": "70000",
                        "years_of_existence_or_work_duration": "between 4 - 9 years",
                        "comp_street_name": "zartech",
                        "comp_house_no": "09",
                        "comp_area": "ibadan",
                        "current_sal_or_business_income": "80000",
                        "payment_period": null,
                        "cvisit_hour_from": "10:25",
                        "cvisit_hour_to": "20:00",
                        "nextofkin_first_name": "Gbadamosi",
                        "nextofkin_middle_name": ".",
                        "nextofkin_last_name": "Olawale",
                        "nextofkin_relationship": "sibling",
                        "nextofkin_gender": "male",
                        "nextofkin_telno": "08071077735",
                        "nextofkin_work_duration": "between 4 - 9 years",
                        "work_guarantor_first_name": "Akeem",
                        "work_guarantor_middle_name": ".",
                        "work_guarantor_last_name": "Olawuyi",
                        "work_guarantor_relationship": "neighbouring worker",
                        "guaadd_nbstop": "odo oba",
                        "guaadd_street": "ola mummy",
                        "guaadd_houseno": "19",
                        "guaadd_addinfo": "ibadan",
                        "gua_area": "odo oba",
                        "work_guarantor_city": "ibadan",
                        "work_guarantor_state": "Oyo",
                        "work_guarantor_gender": "male",
                        "work_guarantor_telno": "08126863654",
                        "work_guarantor_work_duration": "between 4 - 9 years",
                        "personal_guarantor_first_name": "Gbadamosi",
                        "personal_guarantor_middle_name": "Akeem.",
                        "personal_guarantor_last_name": "Olawale",
                        "personal_guarantor_relationship": "friend",
                        "personal_guarantor_city": "ibadan",
                        "personal_guarantor_state": "Oyo",
                        "pguaadd_nbstop": "odo oba",
                        "pguaadd_street": "ola mummy",
                        "pguaadd_houseno": "31",
                        "pguaadd_addinfo": "ibadan",
                        "pgua_area": "odo oba",
                        "personal_guarantor_gender": "male",
                        "personal_guarantor_telno": "08071077735",
                        "personal_guarantor_work_duration": "between 4 - 9 years",
                        "what_product_do_you_need": "maxi tv",
                        "what_do_you_need_it_for": "Personal",
                        "created_at": "2020-07-11 09:33:52",
                        "updated_at": "2020-07-11 09:33:52",
                        "reg_id": null
                    },
                    "order_date": "2018-05-17",
                    "owner": "Olaleye Olalekan Rotimi",
                    "sales_type": {
                        "id": 2,
                        "name": "renewal(DSA)",
                        "created_at": null,
                        "updated_at": null
                    },
                    "branch_id": 2,
                    "owner_id": 161,
                    "down_payment_rate": "twenty plus two",
                    "payment_gateway": null,
                    "order_type": "Altara Credit",
                    "renewal_prompters": {
                        "data": [
                            {
                                "id": 9,
                                "attributes": {
                                    "order_id": 5,
                                    "renewal_prompter_status": "interested",
                                    "owner": "Olaleye Olalekan Rotimi",
                                    "creator": "Ogunyode Joy Oluwatosin",
                                    "branch": "Challenge",
                                    "feedback": "call mee back",
                                    "created_at": {
                                        "date": "2021-10-20 13:12:39.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    },
                                    "updated_at": {
                                        "date": "2021-10-20 13:12:39.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    }
                                }
                            }
                        ]
                    },
                    "last_renewal_prompter_activity": {
                        "id": 9,
                        "attributes": {
                            "order_id": 5,
                            "renewal_prompter_status": "interested",
                            "owner": "Olaleye Olalekan Rotimi",
                            "creator": "Ogunyode Joy Oluwatosin",
                            "branch": "Challenge",
                            "feedback": "call mee back",
                            "created_at": {
                                "date": "2021-10-20 13:12:39.000000",
                                "timezone_type": 3,
                                "timezone": "UTC"
                            },
                            "updated_at": {
                                "date": "2021-10-20 13:12:39.000000",
                                "timezone_type": 3,
                                "timezone": "UTC"
                            }
                        }
                    }
                },
                {
                    "id": 12,
                    "order_number": "AT602E686401",
                    "product_id": 38,
                    "product": {
                        "id": 38,
                        "name": "Ox 20 inch fan",
                        "brand": "Polystar",
                        "category": "Freezers",
                        "retail_price": "30000",
                        "img_url": null,
                        "feature": "",
                        "product_type": "Trssss",
                        "is_active": 1,
                        "user": "Admin",
                        "inventories": {},
                        "created_at": "2021-02-12 15:17:34"
                    },
                    "product_name": "Ox 20 inch fan",
                    "serial_number": null,
                    "repayment_duration": "three_months",
                    "repayment_cycle": "bi_monthly",
                    "customer_id": 23544,
                    "customer_name": "Abraham Salami",
                    "customer_phone": "07064636196",
                    "customer_email": "Abrahambhadmus@gmail.com",
                    "business_type": "Altara Credit Products",
                    "status": "Completed",
                    "branch": "Challenge",
                    "product_price": 33553.67,
                    "down_payment": 13400,
                    "repayment": 20153.7,
                    "discount": [],
                    "single_repayment": 3300,
                    "custom_date": null,
                    "amortization": [
                        {
                            "id": 64,
                            "new_order_id": 12,
                            "expected_payment_date": "2021-03-04",
                            "actual_payment_date": "2021-03-22",
                            "expected_amount": 3300,
                            "actual_amount": 3200,
                            "created_at": "2021-02-18 13:15:16",
                            "updated_at": "2021-03-22 08:53:56"
                        },
                        {
                            "id": 65,
                            "new_order_id": 12,
                            "expected_payment_date": "2021-03-18",
                            "actual_payment_date": "2021-03-22",
                            "expected_amount": 3300,
                            "actual_amount": 3200,
                            "created_at": "2021-02-18 13:15:16",
                            "updated_at": "2021-03-22 08:54:42"
                        },
                        {
                            "id": 66,
                            "new_order_id": 12,
                            "expected_payment_date": "2021-04-01",
                            "actual_payment_date": "2021-05-17",
                            "expected_amount": 3300,
                            "actual_amount": 3200,
                            "created_at": "2021-02-18 13:15:16",
                            "updated_at": "2021-05-17 13:34:04"
                        },
                        {
                            "id": 67,
                            "new_order_id": 12,
                            "expected_payment_date": "2021-04-15",
                            "actual_payment_date": "2021-05-17",
                            "expected_amount": 3300,
                            "actual_amount": 3200,
                            "created_at": "2021-02-18 13:15:16",
                            "updated_at": "2021-05-17 13:34:14"
                        },
                        {
                            "id": 68,
                            "new_order_id": 12,
                            "expected_payment_date": "2021-04-29",
                            "actual_payment_date": "2021-05-17",
                            "expected_amount": 3300,
                            "actual_amount": 3200,
                            "created_at": "2021-02-18 13:15:16",
                            "updated_at": "2021-05-17 13:34:22"
                        },
                        {
                            "id": 69,
                            "new_order_id": 12,
                            "expected_payment_date": "2021-05-13",
                            "actual_payment_date": "2021-05-17",
                            "expected_amount": 3300,
                            "actual_amount": 3200,
                            "created_at": "2021-02-18 13:15:16",
                            "updated_at": "2021-05-17 13:34:31"
                        }
                    ],
                    "notifications": [],
                    "order_payment_method": null,
                    "customer": {
                        "id": 23544,
                        "employee_name": "Muyide Taiwo Abiodun",
                        "user_id": 473,
                        "managed_by": null,
                        "employee_id": "AC/C/452/20",
                        "date_of_registration": "2021-02-16",
                        "branch_id": 2,
                        "first_name": "Abraham",
                        "middle_name": "Bhadmus",
                        "last_name": "Salami",
                        "add_nbstop": "Chemist street",
                        "add_street": "Ring road",
                        "area_address": "Challenge",
                        "add_houseno": "No 14",
                        "add_addinfo_description": "Challenge",
                        "city": "Ibadan",
                        "state": "Oyo",
                        "telephone": "07064636196",
                        "email": "Abrahambhadmus@gmail.com",
                        "gender": "male",
                        "date_of_birth": "1959-11-22",
                        "civil_status": "married",
                        "occupation": "Business owner",
                        "year_together": 15,
                        "type_of_home": "owned",
                        "no_of_rooms": "more than Two room",
                        "duration_of_residence": 8,
                        "people_in_household": 6,
                        "number_of_work": 3,
                        "depend_on_you": 6,
                        "number_of_children": 4,
                        "level_of_education": "university",
                        "visit_hour_from": "08:00",
                        "visit_hour_to": "17:00",
                        "loan_from_institution": "no",
                        "loan_amount": null,
                        "did_you_pay_back": null,
                        "employment_status": "informal(business)",
                        "working_individual_Phone_number": "08168784391",
                        "name_of_company_or_business": "Alienwood limited",
                        "cadd_nbstop": "Ajeigbe",
                        "cadd_addinfo": "Challenge",
                        "company_city": "Ibadan",
                        "company_state": "Oyo",
                        "company_telno": "08168784391",
                        "receive_income_means": null,
                        "post_in_company": null,
                        "days_of_work": "Monday Tuesday Wednesday Thursday Friday monday tuesday friday thursday wednesday",
                        "market_name": "Ring road",
                        "bank_account": "Yes",
                        "monthly_gains": "100000000",
                        "years_of_existence_or_work_duration": "more than 10 years",
                        "comp_street_name": "Ring road",
                        "comp_house_no": "No 40",
                        "comp_area": "Ibadan",
                        "current_sal_or_business_income": "50000000",
                        "payment_period": null,
                        "cvisit_hour_from": "08:00",
                        "cvisit_hour_to": "17:00",
                        "nextofkin_first_name": "Bolanle",
                        "nextofkin_middle_name": "Kolawole",
                        "nextofkin_last_name": "Salami",
                        "nextofkin_relationship": "spouse",
                        "nextofkin_gender": "female",
                        "nextofkin_telno": "08063185775",
                        "nextofkin_work_duration": "more than 10 years",
                        "work_guarantor_first_name": "Abiodun",
                        "work_guarantor_middle_name": "Olaide",
                        "work_guarantor_last_name": "Adewole",
                        "work_guarantor_relationship": "employee",
                        "guaadd_nbstop": "Felele",
                        "guaadd_street": "Olorunsogo",
                        "guaadd_houseno": "No 9",
                        "guaadd_addinfo": "Olorunsogo,felele ibadan",
                        "gua_area": "Ibadan",
                        "work_guarantor_city": "Ibadan",
                        "work_guarantor_state": "Oyo",
                        "work_guarantor_gender": "male",
                        "work_guarantor_telno": "08032421237",
                        "work_guarantor_work_duration": "more than 20 years",
                        "personal_guarantor_first_name": "Komolafe",
                        "personal_guarantor_middle_name": "Yomi",
                        "personal_guarantor_last_name": "Emmanuel",
                        "personal_guarantor_relationship": "friend",
                        "personal_guarantor_city": "Ibadan",
                        "personal_guarantor_state": "Oyo",
                        "pguaadd_nbstop": "Elewure",
                        "pguaadd_street": "Owodu",
                        "pguaadd_houseno": "5",
                        "pguaadd_addinfo": "Akalaexpress,owodu street elewure ibadan",
                        "pgua_area": "Akala",
                        "personal_guarantor_gender": "male",
                        "personal_guarantor_telno": "08069300661",
                        "personal_guarantor_work_duration": "more than 20 years",
                        "what_product_do_you_need": "Many",
                        "what_do_you_need_it_for": "Personal",
                        "created_at": "2021-02-16 09:20:53",
                        "updated_at": "2021-02-16 09:20:53",
                        "reg_id": null
                    },
                    "order_date": "2018-05-18",
                    "owner": "Muyide Taiwo Abiodun",
                    "sales_type": {
                        "id": 1,
                        "name": "new sales",
                        "created_at": null,
                        "updated_at": null
                    },
                    "branch_id": 2,
                    "owner_id": 473,
                    "down_payment_rate": "forty plus two",
                    "payment_gateway": null,
                    "order_type": "Altara Credit",
                    "renewal_prompters": {
                        "data": [
                            {
                                "id": 1,
                                "attributes": {
                                    "order_id": 12,
                                    "renewal_prompter_status": "renewed",
                                    "owner": "Muyide Taiwo Abiodun",
                                    "creator": "Ogunyode Joy Oluwatosin",
                                    "branch": "Challenge",
                                    "feedback": "call mee back",
                                    "created_at": {
                                        "date": "2021-10-19 20:10:30.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    },
                                    "updated_at": {
                                        "date": "2021-10-19 20:10:30.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    }
                                }
                            },
                            {
                                "id": 3,
                                "attributes": {
                                    "order_id": 12,
                                    "renewal_prompter_status": "contacted",
                                    "owner": "Muyide Taiwo Abiodun",
                                    "creator": "Ogunyode Joy Oluwatosin",
                                    "branch": "Challenge",
                                    "feedback": "call mee back",
                                    "created_at": {
                                        "date": "2021-10-20 10:10:19.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    },
                                    "updated_at": {
                                        "date": "2021-10-20 10:10:19.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    }
                                }
                            },
                            {
                                "id": 4,
                                "attributes": {
                                    "order_id": 12,
                                    "renewal_prompter_status": "contacted",
                                    "owner": "Muyide Taiwo Abiodun",
                                    "creator": "Ogunyode Joy Oluwatosin",
                                    "branch": "Challenge",
                                    "feedback": "call mee back",
                                    "created_at": {
                                        "date": "2021-10-20 10:10:38.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    },
                                    "updated_at": {
                                        "date": "2021-10-20 10:10:38.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    }
                                }
                            },
                            {
                                "id": 5,
                                "attributes": {
                                    "order_id": 12,
                                    "renewal_prompter_status": "interested",
                                    "owner": "Muyide Taiwo Abiodun",
                                    "creator": "Ogunyode Joy Oluwatosin",
                                    "branch": "Challenge",
                                    "feedback": "call mee back",
                                    "created_at": {
                                        "date": "2021-10-20 10:14:26.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    },
                                    "updated_at": {
                                        "date": "2021-10-20 10:14:26.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    }
                                }
                            },
                            {
                                "id": 10,
                                "attributes": {
                                    "order_id": 12,
                                    "renewal_prompter_status": "contacted",
                                    "owner": "Muyide Taiwo Abiodun",
                                    "creator": "Ogunyode Joy Oluwatosin",
                                    "branch": "Challenge",
                                    "feedback": "I should show first",
                                    "created_at": {
                                        "date": "2021-10-22 13:13:50.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    },
                                    "updated_at": {
                                        "date": "2021-10-22 13:13:50.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    }
                                }
                            },
                            {
                                "id": 11,
                                "attributes": {
                                    "order_id": 12,
                                    "renewal_prompter_status": "interested",
                                    "owner": "Muyide Taiwo Abiodun",
                                    "creator": "Ogunyode Joy Oluwatosin",
                                    "branch": "Challenge",
                                    "feedback": "Intrested for order 401",
                                    "created_at": {
                                        "date": "2021-10-22 13:20:15.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    },
                                    "updated_at": {
                                        "date": "2021-10-22 13:20:15.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    }
                                }
                            }
                        ]
                    },
                    "last_renewal_prompter_activity": {
                        "id": 11,
                        "attributes": {
                            "order_id": 12,
                            "renewal_prompter_status": "interested",
                            "owner": "Muyide Taiwo Abiodun",
                            "creator": "Ogunyode Joy Oluwatosin",
                            "branch": "Challenge",
                            "feedback": "Intrested for order 401",
                            "created_at": {
                                "date": "2021-10-22 13:20:15.000000",
                                "timezone_type": 3,
                                "timezone": "UTC"
                            },
                            "updated_at": {
                                "date": "2021-10-22 13:20:15.000000",
                                "timezone_type": 3,
                                "timezone": "UTC"
                            }
                        }
                    }
                },
                {
                    "id": 20,
                    "order_number": "AT6033963284",
                    "product_id": 56,
                    "product": {
                        "id": 56,
                        "name": "Max 32 inch Led TV",
                        "brand": "Polystar",
                        "category": "Freezers",
                        "retail_price": "68500",
                        "img_url": null,
                        "feature": "",
                        "product_type": "Trssss",
                        "is_active": 1,
                        "user": "Admin",
                        "inventories": {},
                        "created_at": "2021-02-12 15:17:34"
                    },
                    "product_name": "Max 32 inch Led TV",
                    "serial_number": null,
                    "repayment_duration": "six_months",
                    "repayment_cycle": "bi_monthly",
                    "customer_id": 23623,
                    "customer_name": "Sunmibola Elizabeth",
                    "customer_phone": "09056964804",
                    "customer_email": "elizabeth@gmail.com",
                    "business_type": "Altara Credit Products",
                    "status": "Completed",
                    "branch": "Lifestyle Iwo-Road",
                    "product_price": 69726.05,
                    "down_payment": 27800,
                    "repayment": 41926,
                    "discount": [],
                    "single_repayment": 3400,
                    "custom_date": null,
                    "amortization": [
                        {
                            "id": 136,
                            "new_order_id": 20,
                            "expected_payment_date": "2021-03-08",
                            "actual_payment_date": "2021-03-09",
                            "expected_amount": 3400,
                            "actual_amount": 3400,
                            "created_at": "2021-02-22 11:32:02",
                            "updated_at": "2021-03-09 10:11:23"
                        },
                        {
                            "id": 137,
                            "new_order_id": 20,
                            "expected_payment_date": "2021-03-22",
                            "actual_payment_date": "2021-03-24",
                            "expected_amount": 3400,
                            "actual_amount": 3400,
                            "created_at": "2021-02-22 11:32:02",
                            "updated_at": "2021-03-24 08:43:40"
                        },
                        {
                            "id": 138,
                            "new_order_id": 20,
                            "expected_payment_date": "2021-04-05",
                            "actual_payment_date": "2021-04-20",
                            "expected_amount": 3400,
                            "actual_amount": 3400,
                            "created_at": "2021-02-22 11:32:02",
                            "updated_at": "2021-04-20 11:01:07"
                        },
                        {
                            "id": 139,
                            "new_order_id": 20,
                            "expected_payment_date": "2021-04-19",
                            "actual_payment_date": "2021-05-18",
                            "expected_amount": 3400,
                            "actual_amount": 3400,
                            "created_at": "2021-02-22 11:32:02",
                            "updated_at": "2021-05-18 12:47:11"
                        },
                        {
                            "id": 140,
                            "new_order_id": 20,
                            "expected_payment_date": "2021-05-03",
                            "actual_payment_date": "2021-05-18",
                            "expected_amount": 3400,
                            "actual_amount": 3400,
                            "created_at": "2021-02-22 11:32:02",
                            "updated_at": "2021-05-18 12:47:26"
                        },
                        {
                            "id": 141,
                            "new_order_id": 20,
                            "expected_payment_date": "2021-05-17",
                            "actual_payment_date": "2021-05-19",
                            "expected_amount": 3400,
                            "actual_amount": 3400,
                            "created_at": "2021-02-22 11:32:02",
                            "updated_at": "2021-05-19 11:26:17"
                        },
                        {
                            "id": 142,
                            "new_order_id": 20,
                            "expected_payment_date": "2021-05-31",
                            "actual_payment_date": "2021-06-02",
                            "expected_amount": 3400,
                            "actual_amount": 3400,
                            "created_at": "2021-02-22 11:32:02",
                            "updated_at": "2021-06-02 12:17:08"
                        },
                        {
                            "id": 143,
                            "new_order_id": 20,
                            "expected_payment_date": "2021-06-14",
                            "actual_payment_date": "2021-06-16",
                            "expected_amount": 3400,
                            "actual_amount": 3400,
                            "created_at": "2021-02-22 11:32:02",
                            "updated_at": "2021-06-16 12:39:46"
                        },
                        {
                            "id": 144,
                            "new_order_id": 20,
                            "expected_payment_date": "2021-06-28",
                            "actual_payment_date": "2021-06-30",
                            "expected_amount": 3400,
                            "actual_amount": 3400,
                            "created_at": "2021-02-22 11:32:02",
                            "updated_at": "2021-06-30 15:39:35"
                        },
                        {
                            "id": 145,
                            "new_order_id": 20,
                            "expected_payment_date": "2021-07-12",
                            "actual_payment_date": "2021-07-14",
                            "expected_amount": 3400,
                            "actual_amount": 3400,
                            "created_at": "2021-02-22 11:32:02",
                            "updated_at": "2021-07-14 13:03:31"
                        },
                        {
                            "id": 146,
                            "new_order_id": 20,
                            "expected_payment_date": "2021-07-26",
                            "actual_payment_date": "2021-07-22",
                            "expected_amount": 3400,
                            "actual_amount": 3400,
                            "created_at": "2021-02-22 11:32:02",
                            "updated_at": "2021-07-22 12:38:59"
                        },
                        {
                            "id": 147,
                            "new_order_id": 20,
                            "expected_payment_date": "2021-08-09",
                            "actual_payment_date": "2021-08-06",
                            "expected_amount": 3400,
                            "actual_amount": 3400,
                            "created_at": "2021-02-22 11:32:02",
                            "updated_at": "2021-08-06 16:47:58"
                        }
                    ],
                    "notifications": [],
                    "order_payment_method": null,
                    "customer": {
                        "id": 23623,
                        "employee_name": "Ariyo Joshua",
                        "user_id": 284,
                        "managed_by": null,
                        "employee_id": "AC/C/273/19",
                        "date_of_registration": "2021-02-19",
                        "branch_id": 11,
                        "first_name": "Sunmibola",
                        "middle_name": "Omoyemi",
                        "last_name": "Elizabeth",
                        "add_nbstop": "Alakia",
                        "add_street": "Fabiyi zone",
                        "area_address": "Alakia",
                        "add_houseno": "6",
                        "add_addinfo_description": "Alakia",
                        "city": "Ibadan",
                        "state": "Oyo",
                        "telephone": "09056964804",
                        "email": "elizabeth@gmail.com",
                        "gender": "female",
                        "date_of_birth": "1961-02-19",
                        "civil_status": "married",
                        "occupation": "Miscellaneous",
                        "year_together": 25,
                        "type_of_home": "owned",
                        "no_of_rooms": "two room",
                        "duration_of_residence": 5,
                        "people_in_household": 5,
                        "number_of_work": 2,
                        "depend_on_you": 3,
                        "number_of_children": 3,
                        "level_of_education": "secondary",
                        "visit_hour_from": "09:00",
                        "visit_hour_to": "18:00",
                        "loan_from_institution": "no",
                        "loan_amount": null,
                        "did_you_pay_back": null,
                        "employment_status": "informal(business)",
                        "working_individual_Phone_number": "09056964804",
                        "name_of_company_or_business": "Trader",
                        "cadd_nbstop": "Alakia",
                        "cadd_addinfo": "Alakia",
                        "company_city": "Ibadan",
                        "company_state": "Oyo",
                        "company_telno": "09056964804",
                        "receive_income_means": null,
                        "post_in_company": null,
                        "days_of_work": "Monday Tuesday Wednesday Thursday Friday monday tuesday wednesday thursday friday saturday",
                        "market_name": "Omoyemi store",
                        "bank_account": "Yes",
                        "monthly_gains": "60000",
                        "years_of_existence_or_work_duration": "between 4 - 9 years",
                        "comp_street_name": "Alakia",
                        "comp_house_no": "11",
                        "comp_area": "Alakia",
                        "current_sal_or_business_income": "60000",
                        "payment_period": null,
                        "cvisit_hour_from": "10:00",
                        "cvisit_hour_to": "17:30",
                        "nextofkin_first_name": "Abimbola",
                        "nextofkin_middle_name": "Omobukola",
                        "nextofkin_last_name": "Sunmibola",
                        "nextofkin_relationship": "child",
                        "nextofkin_gender": "female",
                        "nextofkin_telno": "08157749728",
                        "nextofkin_work_duration": "2 years",
                        "work_guarantor_first_name": "Babatunde",
                        "work_guarantor_middle_name": "Olabanji",
                        "work_guarantor_last_name": "Olalekan",
                        "work_guarantor_relationship": "co-worker",
                        "guaadd_nbstop": "Alakia",
                        "guaadd_street": "Alakia",
                        "guaadd_houseno": "7",
                        "guaadd_addinfo": "Alakia",
                        "gua_area": "Alakia",
                        "work_guarantor_city": "Ibadan",
                        "work_guarantor_state": "Oyo",
                        "work_guarantor_gender": "male",
                        "work_guarantor_telno": "09050907955",
                        "work_guarantor_work_duration": "2 years",
                        "personal_guarantor_first_name": "Abimbola",
                        "personal_guarantor_middle_name": "Omobukola",
                        "personal_guarantor_last_name": "Sunmibola",
                        "personal_guarantor_relationship": "family",
                        "personal_guarantor_city": "Ibadan",
                        "personal_guarantor_state": "Oyo",
                        "pguaadd_nbstop": "Alakia",
                        "pguaadd_street": "Fabiyi zone",
                        "pguaadd_houseno": "6",
                        "pguaadd_addinfo": "Alakia",
                        "pgua_area": "Alakia",
                        "personal_guarantor_gender": "female",
                        "personal_guarantor_telno": "08157749728",
                        "personal_guarantor_work_duration": "2 years",
                        "what_product_do_you_need": "Maxi TV 32 inches",
                        "what_do_you_need_it_for": "Personal use",
                        "created_at": "2021-02-19 15:46:37",
                        "updated_at": "2021-02-19 15:46:37",
                        "reg_id": null
                    },
                    "order_date": "2021-02-22",
                    "owner": "",
                    "sales_type": {
                        "id": 1,
                        "name": "new sales",
                        "created_at": null,
                        "updated_at": null
                    },
                    "branch_id": 11,
                    "owner_id": "",
                    "down_payment_rate": "forty plus two",
                    "payment_gateway": null,
                    "order_type": "Altara Credit",
                    "renewal_prompters": {
                        "data": [
                            {
                                "id": 6,
                                "attributes": {
                                    "order_id": 20,
                                    "renewal_prompter_status": "interested",
                                    "owner": "",
                                    "creator": "Lawani David Oluwadaisi",
                                    "branch": "Lifestyle Iwo-Road",
                                    "feedback": "call mee back",
                                    "created_at": {
                                        "date": "2021-10-20 10:41:53.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    },
                                    "updated_at": {
                                        "date": "2021-10-20 10:41:53.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    }
                                }
                            }
                        ]
                    },
                    "last_renewal_prompter_activity": {
                        "id": 6,
                        "attributes": {
                            "order_id": 20,
                            "renewal_prompter_status": "interested",
                            "owner": "",
                            "creator": "Lawani David Oluwadaisi",
                            "branch": "Lifestyle Iwo-Road",
                            "feedback": "call mee back",
                            "created_at": {
                                "date": "2021-10-20 10:41:53.000000",
                                "timezone_type": 3,
                                "timezone": "UTC"
                            },
                            "updated_at": {
                                "date": "2021-10-20 10:41:53.000000",
                                "timezone_type": 3,
                                "timezone": "UTC"
                            }
                        }
                    }
                },
                {
                    "id": 34,
                    "order_number": "AT603671B122",
                    "product_id": 4,
                    "product": {
                        "id": 4,
                        "name": "His 100l Chest freezer",
                        "brand": "Polystar",
                        "category": "Freezers",
                        "retail_price": "87000",
                        "img_url": null,
                        "feature": "",
                        "product_type": "Trssss",
                        "is_active": 1,
                        "user": "Admin",
                        "inventories": {},
                        "created_at": "2021-02-12 15:17:33"
                    },
                    "product_name": "His 100l Chest freezer",
                    "serial_number": null,
                    "repayment_duration": "six_months",
                    "repayment_cycle": "bi_monthly",
                    "customer_id": 23486,
                    "customer_name": "MARIAM OLAOSHEBIKAN",
                    "customer_phone": "08144386368",
                    "customer_email": "",
                    "business_type": "Altara Credit Products",
                    "status": "Active",
                    "branch": "Taiwo Road",
                    "product_price": 112210.29,
                    "down_payment": 44800,
                    "repayment": 67410.3,
                    "discount": [],
                    "single_repayment": 5600,
                    "custom_date": null,
                    "amortization": [
                        {
                            "id": 304,
                            "new_order_id": 34,
                            "expected_payment_date": "2021-03-10",
                            "actual_payment_date": "2021-04-23",
                            "expected_amount": 5600,
                            "actual_amount": 5400,
                            "created_at": "2021-02-24 15:33:05",
                            "updated_at": "2021-04-23 10:31:37"
                        },
                        {
                            "id": 305,
                            "new_order_id": 34,
                            "expected_payment_date": "2021-03-24",
                            "actual_payment_date": "2021-04-23",
                            "expected_amount": 5600,
                            "actual_amount": 5600,
                            "created_at": "2021-02-24 15:33:05",
                            "updated_at": "2021-04-23 10:32:24"
                        },
                        {
                            "id": 306,
                            "new_order_id": 34,
                            "expected_payment_date": "2021-04-07",
                            "actual_payment_date": "2021-05-14",
                            "expected_amount": 5600,
                            "actual_amount": 5600,
                            "created_at": "2021-02-24 15:33:05",
                            "updated_at": "2021-05-14 11:25:14"
                        },
                        {
                            "id": 307,
                            "new_order_id": 34,
                            "expected_payment_date": "2021-04-21",
                            "actual_payment_date": "2021-08-13",
                            "expected_amount": 5600,
                            "actual_amount": 5600,
                            "created_at": "2021-02-24 15:33:05",
                            "updated_at": "2021-08-13 11:51:14"
                        },
                        {
                            "id": 308,
                            "new_order_id": 34,
                            "expected_payment_date": "2021-05-05",
                            "actual_payment_date": "2021-08-13",
                            "expected_amount": 5600,
                            "actual_amount": 5600,
                            "created_at": "2021-02-24 15:33:05",
                            "updated_at": "2021-08-13 11:51:20"
                        },
                        {
                            "id": 309,
                            "new_order_id": 34,
                            "expected_payment_date": "2021-05-19",
                            "actual_payment_date": "2021-08-13",
                            "expected_amount": 5600,
                            "actual_amount": 5600,
                            "created_at": "2021-02-24 15:33:05",
                            "updated_at": "2021-08-13 11:51:35"
                        },
                        {
                            "id": 310,
                            "new_order_id": 34,
                            "expected_payment_date": "2021-06-02",
                            "actual_payment_date": null,
                            "expected_amount": 5600,
                            "actual_amount": 0,
                            "created_at": "2021-02-24 15:33:05",
                            "updated_at": "2021-02-24 15:33:05"
                        },
                        {
                            "id": 311,
                            "new_order_id": 34,
                            "expected_payment_date": "2021-06-16",
                            "actual_payment_date": null,
                            "expected_amount": 5600,
                            "actual_amount": 0,
                            "created_at": "2021-02-24 15:33:05",
                            "updated_at": "2021-02-24 15:33:05"
                        },
                        {
                            "id": 312,
                            "new_order_id": 34,
                            "expected_payment_date": "2021-06-30",
                            "actual_payment_date": null,
                            "expected_amount": 5600,
                            "actual_amount": 0,
                            "created_at": "2021-02-24 15:33:05",
                            "updated_at": "2021-02-24 15:33:05"
                        },
                        {
                            "id": 313,
                            "new_order_id": 34,
                            "expected_payment_date": "2021-07-14",
                            "actual_payment_date": null,
                            "expected_amount": 5600,
                            "actual_amount": 0,
                            "created_at": "2021-02-24 15:33:05",
                            "updated_at": "2021-02-24 15:33:05"
                        },
                        {
                            "id": 314,
                            "new_order_id": 34,
                            "expected_payment_date": "2021-07-28",
                            "actual_payment_date": null,
                            "expected_amount": 5600,
                            "actual_amount": 0,
                            "created_at": "2021-02-24 15:33:05",
                            "updated_at": "2021-02-24 15:33:05"
                        },
                        {
                            "id": 315,
                            "new_order_id": 34,
                            "expected_payment_date": "2021-08-11",
                            "actual_payment_date": null,
                            "expected_amount": 5600,
                            "actual_amount": 0,
                            "created_at": "2021-02-24 15:33:05",
                            "updated_at": "2021-02-24 15:33:05"
                        }
                    ],
                    "notifications": [],
                    "order_payment_method": null,
                    "customer": {
                        "id": 23486,
                        "employee_name": "Medewase Elizabeth Temitope",
                        "user_id": 432,
                        "managed_by": null,
                        "employee_id": "AC/C/413/20",
                        "date_of_registration": "2021-02-11",
                        "branch_id": 12,
                        "first_name": "MARIAM",
                        "middle_name": null,
                        "last_name": "OLAOSHEBIKAN",
                        "add_nbstop": "Agaka",
                        "add_street": "Ile Eleran",
                        "area_address": "Agaka",
                        "add_houseno": "27",
                        "add_addinfo_description": "27 ile eleran agaka",
                        "city": "Ilorin",
                        "state": "Kwara",
                        "telephone": "08144386368",
                        "email": null,
                        "gender": "female",
                        "date_of_birth": "1983-09-02",
                        "civil_status": "married",
                        "occupation": "Drinks",
                        "year_together": 14,
                        "type_of_home": "family",
                        "no_of_rooms": "two room",
                        "duration_of_residence": 12,
                        "people_in_household": 4,
                        "number_of_work": 2,
                        "depend_on_you": 2,
                        "number_of_children": 4,
                        "level_of_education": "primary",
                        "visit_hour_from": "19:00",
                        "visit_hour_to": "18:00",
                        "loan_from_institution": "no",
                        "loan_amount": null,
                        "did_you_pay_back": null,
                        "employment_status": "informal(business)",
                        "working_individual_Phone_number": "08144386368",
                        "name_of_company_or_business": "Drinks",
                        "cadd_nbstop": "Oja oba",
                        "cadd_addinfo": "Mrs filling station oja ilorin",
                        "company_city": "Ilorin",
                        "company_state": "Kwara",
                        "company_telno": "08144386368",
                        "receive_income_means": null,
                        "post_in_company": null,
                        "days_of_work": "Monday Tuesday Wednesday Thursday Friday monday tuesday wednesday thursday friday saturday",
                        "market_name": "Oja oba",
                        "bank_account": "No",
                        "monthly_gains": "35000",
                        "years_of_existence_or_work_duration": "between 4 - 9 years",
                        "comp_street_name": "Mrs filling station",
                        "comp_house_no": "2",
                        "comp_area": "Oja oba",
                        "current_sal_or_business_income": "40000",
                        "payment_period": null,
                        "cvisit_hour_from": "07:00",
                        "cvisit_hour_to": "18:00",
                        "nextofkin_first_name": "Yusuf",
                        "nextofkin_middle_name": "Yusuf",
                        "nextofkin_last_name": "Owolabi",
                        "nextofkin_relationship": "child",
                        "nextofkin_gender": "male",
                        "nextofkin_telno": "08130038430",
                        "nextofkin_work_duration": "between 4 - 9 years",
                        "work_guarantor_first_name": "Shakirat",
                        "work_guarantor_middle_name": "Shakirat",
                        "work_guarantor_last_name": "Abdulrasheed",
                        "work_guarantor_relationship": "supervisor",
                        "guaadd_nbstop": "Gaa saka",
                        "guaadd_street": "Gas saka",
                        "guaadd_houseno": "2",
                        "guaadd_addinfo": "Gas saka along sukat filling station",
                        "gua_area": "Gas saka",
                        "work_guarantor_city": "Ilorin",
                        "work_guarantor_state": "Kwara",
                        "work_guarantor_gender": "female",
                        "work_guarantor_telno": "07062824869",
                        "work_guarantor_work_duration": "between 4 - 9 years",
                        "personal_guarantor_first_name": "Kola",
                        "personal_guarantor_middle_name": "Kola",
                        "personal_guarantor_last_name": "Olaoshebikan",
                        "personal_guarantor_relationship": "family",
                        "personal_guarantor_city": "Ilorin",
                        "personal_guarantor_state": "Kwara",
                        "pguaadd_nbstop": "Agaka",
                        "pguaadd_street": "Ile eleran",
                        "pguaadd_houseno": "27",
                        "pguaadd_addinfo": "No 27 ile eleran Agaka",
                        "pgua_area": "Agaka",
                        "personal_guarantor_gender": "male",
                        "personal_guarantor_telno": "08066000008",
                        "personal_guarantor_work_duration": "between 4 - 9 years",
                        "what_product_do_you_need": "Freezer",
                        "what_do_you_need_it_for": "Personal use",
                        "created_at": "2021-02-11 16:42:26",
                        "updated_at": "2021-02-11 16:42:26",
                        "reg_id": null
                    },
                    "order_date": "2021-02-24",
                    "owner": "Medewase Elizabeth Temitope",
                    "sales_type": {
                        "id": 1,
                        "name": "new sales",
                        "created_at": null,
                        "updated_at": null
                    },
                    "branch_id": 12,
                    "owner_id": 432,
                    "down_payment_rate": "forty plus two",
                    "payment_gateway": null,
                    "order_type": "Altara Credit",
                    "renewal_prompters": {
                        "data": [
                            {
                                "id": 7,
                                "attributes": {
                                    "order_id": 34,
                                    "renewal_prompter_status": "interested",
                                    "owner": "Medewase Elizabeth Temitope",
                                    "creator": "Babatunde Ibrahim",
                                    "branch": "Taiwo Road",
                                    "feedback": "call mee back",
                                    "created_at": {
                                        "date": "2021-10-20 10:56:00.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    },
                                    "updated_at": {
                                        "date": "2021-10-20 10:56:00.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    }
                                }
                            },
                            {
                                "id": 8,
                                "attributes": {
                                    "order_id": 34,
                                    "renewal_prompter_status": "interested",
                                    "owner": "Medewase Elizabeth Temitope",
                                    "creator": "Babatunde Ibrahim",
                                    "branch": "Taiwo Road",
                                    "feedback": "call mee back",
                                    "created_at": {
                                        "date": "2021-10-20 10:56:14.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    },
                                    "updated_at": {
                                        "date": "2021-10-20 10:56:14.000000",
                                        "timezone_type": 3,
                                        "timezone": "UTC"
                                    }
                                }
                            }
                        ]
                    },
                    "last_renewal_prompter_activity": {
                        "id": 8,
                        "attributes": {
                            "order_id": 34,
                            "renewal_prompter_status": "interested",
                            "owner": "Medewase Elizabeth Temitope",
                            "creator": "Babatunde Ibrahim",
                            "branch": "Taiwo Road",
                            "feedback": "call mee back",
                            "created_at": {
                                "date": "2021-10-20 10:56:14.000000",
                                "timezone_type": 3,
                                "timezone": "UTC"
                            },
                            "updated_at": {
                                "date": "2021-10-20 10:56:14.000000",
                                "timezone_type": 3,
                                "timezone": "UTC"
                            }
                        }
                    }
                }
            ],
            "first_page_url": "http://localhost:7070/api/renewal/prompters?page=1",
            "from": 1,
            "last_page": 1,
            "last_page_url": "http://localhost:7070/api/renewal/prompters?page=1",
            "next_page_url": null,
            "path": "http://localhost:7070/api/renewal/prompters",
            "per_page": 10,
            "prev_page_url": null,
            "to": 4,
            "total": 4
        }
    },
    "message": "Completed orders and renewal prompter stats retrieved successfully"```

##  ***
* Endpoint: /api/collection
* Method: POST
* Payload:
```
      {
	"visited": 1,
	"feedback": "Come back",
	"type": "first_collection",
	"order_id": 106
      }
```
* Response:
```
    {
    "status": "success",
    "data": [],
    "message": "Saved Successfully"
}
```