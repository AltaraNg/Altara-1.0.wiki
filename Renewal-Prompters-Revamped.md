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
    "message": "Completed orders and renewal prompter stats retrieved successfully"
```

## Get Top 10 Agent sales history

* Endpoint: /api/renewal/prompters/stats
* Method: GET
* QUERY
```
{ isCompletedOrder: true,  orderHasTwoPaymentsLeft: ture, filterOrderByBranch:true }
```
* Response:
```
  {
    "status": "success",
    "data": {
        "renewal_prompter_agents_stat": [
            {
                "agent_id": 473,
                "agent_name": "Muyide Taiwo Abiodun",
                "number_sales": 18,
                "total_renewals": 2
            },
            {
                "agent_id": 2,
                "agent_name": "Oluyege Paul Ayooluwa",
                "number_sales": 1,
                "total_renewals": 0
            },
            {
                "agent_id": 541,
                "agent_name": "Adelusi Oluwadare Sunday",
                "number_sales": 1,
                "total_renewals": 0
            },
            {
                "agent_id": 576,
                "agent_name": "Olajide Ayobami Oluwaseyi",
                "number_sales": 4,
                "total_renewals": 0
            },
            {
                "agent_id": 573,
                "agent_name": "Babatunde Qozeem",
                "number_sales": 1,
                "total_renewals": 0
            },
            {
                "agent_id": 562,
                "agent_name": "Nwagu Uzoamaka Cordilliar",
                "number_sales": 1,
                "total_renewals": 0
            },
            {
                "agent_id": 555,
                "agent_name": "Adewuyi Isaiah Oluwatoyin",
                "number_sales": 1,
                "total_renewals": 0
            },
            {
                "agent_id": 550,
                "agent_name": "Ojebode Femi Theophelus",
                "number_sales": 3,
                "total_renewals": 0
            },
            {
                "agent_id": 547,
                "agent_name": "Durodola Babtunde Adisa",
                "number_sales": 2,
                "total_renewals": 0
            },
            {
                "agent_id": 540,
                "agent_name": "Ayodele Olutoye Simeon",
                "number_sales": 2,
                "total_renewals": 0
            }
        ]
    },
    "message": "renewal prompter agents statistics retrieved successfully"
}
```

## Download Renwal Prompter List of Customers

* Endpoint: /api/renewal/prompters/customer-list
* Method: GET
* QUERY
```
{ isCompletedOrder: true,  orderHasTwoPaymentsLeft: ture, filterOrderByBranch:true }
```
* Response:
```
 csv file
```