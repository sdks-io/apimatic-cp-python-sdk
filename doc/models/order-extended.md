
# Order Extended

Order extended with additional information.

*This model accepts additional fields of type Any.*

## Structure

`OrderExtended`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `price_summary` | [`PriceSummary`](../../doc/models/price-summary.md) | Required | Summary or breakdown of the pricing of each individual item<br>being purchased as part of an order, along with the total cost to the Buyer. |
| `buyer` | [`Buyer`](../../doc/models/buyer.md) | Optional | Buyer information. |
| `industry_data` | [`IndustryData`](../../doc/models/industry-data.md) | Optional | Industry specific data required based on agreements between merchant and acquirers and for fraud detection. |
| `rewards` | [`List[Reward]`](../../doc/models/reward.md) | Optional | - |
| `sales_channel` | [`SalesChannel`](../../doc/models/sales-channel.md) | Required | - IBE - Internet Booking Engine<br>- CC - Customer Care |
| `hpp_data` | [`HppData`](../../doc/models/hpp-data.md) | Required | HPP data for the order. |
| `custom` | `Dict[str, str]` | Optional | Custom data to attach to the order for tracking and analytical reasons by a merchant.<br><br>**No sensitive data should ever be passed in custom fields.**<br><br>> Note: These properties are not used by CellPoint Digital for any payment processing and will not be passed to any acquirers. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "priceSummary": {
    "lineItems": [
      {
        "sku": "SKU-001",
        "title": "Product 1",
        "quantity": 1,
        "type": "PRODUCT",
        "unitPrice": {
          "currency": "USD",
          "value": 10000,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "totalPrice": {
          "currency": "USD",
          "value": 10000,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "authorizationGroupId": "authorizationGroupId8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "taxLines": [],
    "subTotalPrice": {
      "currency": "USD",
      "value": 10000,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "totalPrice": {
      "currency": "USD",
      "value": 10000,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "authorizationGroups": [
      {
        "id": "PACKAGE",
        "totalAmount": {
          "currency": "USD",
          "value": 15000,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "statementDescriptor": "Flight Package",
        "type": "PAYMENT",
        "externalSupplier": "externalSupplier8",
        "merchant": "merchant0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": "INSURANCE",
        "totalAmount": {
          "currency": "USD",
          "value": 20000,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "statementDescriptor": "Travel Insurance",
        "merchant": "INSURANCE_PROVIDER",
        "type": "EXTERNAL",
        "externalSupplier": "externalSupplier8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "salesChannel": "IBE",
  "hppData": {
    "pageType": "FULL_PAGE_REDIRECT",
    "completionRedirect": {
      "successUrl": "https://merchant-site.com/payments/success",
      "cancelUrl": "https://merchant-site.com/payments/cancel",
      "failureUrl": "https://merchant-site.com/payments/failure",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "callbackUrl": "https://api.merchant-site.com/payments/cpd/callback",
    "taxesAndFeesBreakdownPage": {
      "sections": [
        {
          "type": "AIR",
          "rows": [
            {
              "title": "US Transportation Tax",
              "amount": {
                "currency": "USD",
                "value": 101,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              "amountDescriptor": "x3 Passengers",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            }
          ],
          "totalRow": {
            "title": "Total Taxes and Fees",
            "amount": {
              "currency": "USD",
              "value": 101,
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "breadcrumbs": [
      {
        "title": "Payment",
        "status": "IN_PROGRESS",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "onSitePaymentsRequired": [
      {
        "type": "type4",
        "rows": [
          {
            "title": "title6",
            "amount": {
              "currency": "currency2",
              "value": 110,
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "amountDescriptor": "amountDescriptor0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "totalRow": {
          "title": "title4",
          "amount": {
            "currency": "currency2",
            "value": 110,
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "type": "type4",
        "rows": [
          {
            "title": "title6",
            "amount": {
              "currency": "currency2",
              "value": 110,
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "amountDescriptor": "amountDescriptor0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "totalRow": {
          "title": "title4",
          "amount": {
            "currency": "currency2",
            "value": 110,
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "custom": {
    "property1": "value1"
  },
  "buyer": {
    "name": {
      "givenName": "givenName4",
      "familyName": "familyName8",
      "middleName": "middleName8",
      "namePrefix": "namePrefix2",
      "nameSuffix": "nameSuffix0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "isGuest": false,
    "account": {
      "username": "username0",
      "emailAddress": "emailAddress0",
      "accountType": "INDIVIDUAL",
      "accountStatus": "SUSPENDED",
      "accountLevel": "accountLevel2",
      "dateOfBirth": "2016-03-13",
      "gender": "OTHER",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "merchantCustomerId": "merchantCustomerId4",
    "locale": "locale8",
    "country": "country4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "industryData": {
    "airlineData": [
      {
        "pnr": "pnr2",
        "itineraryType": "ONE_WAY",
        "passengers": [
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "middleName": "middleName6",
            "namePrefix": "namePrefix0",
            "nameSuffix": "nameSuffix2",
            "dateOfBirth": "2016-03-13",
            "gender": "MALE",
            "id": "id8",
            "type": "type2",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "middleName": "middleName6",
            "namePrefix": "namePrefix0",
            "nameSuffix": "nameSuffix2",
            "dateOfBirth": "2016-03-13",
            "gender": "MALE",
            "id": "id8",
            "type": "type2",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "itinerary": [
          {
            "journeySegment": "MULTI_CITY_9",
            "legs": [
              {
                "id": "id0",
                "origin": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "destination": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "departureTime": "2016-03-13T12:52:32.123Z",
                "arrivalTime": "2016-03-13T12:52:32.123Z",
                "bookingClassCode": "bookingClassCode2",
                "serviceLevel": "serviceLevel6",
                "carrier": {
                  "code": "code0",
                  "name": "name2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "flightNumber": "flightNumber0",
                "codeshare": {
                  "operatingCarrier": {
                    "code": "code8",
                    "name": "name0",
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  "operatingFlightNumber": "operatingFlightNumber2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "id": "id0",
                "origin": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "destination": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "departureTime": "2016-03-13T12:52:32.123Z",
                "arrivalTime": "2016-03-13T12:52:32.123Z",
                "bookingClassCode": "bookingClassCode2",
                "serviceLevel": "serviceLevel6",
                "carrier": {
                  "code": "code0",
                  "name": "name2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "flightNumber": "flightNumber0",
                "codeshare": {
                  "operatingCarrier": {
                    "code": "code8",
                    "name": "name0",
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  "operatingFlightNumber": "operatingFlightNumber2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "id": "id0",
                "origin": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "destination": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "departureTime": "2016-03-13T12:52:32.123Z",
                "arrivalTime": "2016-03-13T12:52:32.123Z",
                "bookingClassCode": "bookingClassCode2",
                "serviceLevel": "serviceLevel6",
                "carrier": {
                  "code": "code0",
                  "name": "name2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "flightNumber": "flightNumber0",
                "codeshare": {
                  "operatingCarrier": {
                    "code": "code8",
                    "name": "name0",
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  "operatingFlightNumber": "operatingFlightNumber2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              }
            ],
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "journeySegment": "MULTI_CITY_9",
            "legs": [
              {
                "id": "id0",
                "origin": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "destination": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "departureTime": "2016-03-13T12:52:32.123Z",
                "arrivalTime": "2016-03-13T12:52:32.123Z",
                "bookingClassCode": "bookingClassCode2",
                "serviceLevel": "serviceLevel6",
                "carrier": {
                  "code": "code0",
                  "name": "name2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "flightNumber": "flightNumber0",
                "codeshare": {
                  "operatingCarrier": {
                    "code": "code8",
                    "name": "name0",
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  "operatingFlightNumber": "operatingFlightNumber2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "id": "id0",
                "origin": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "destination": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "departureTime": "2016-03-13T12:52:32.123Z",
                "arrivalTime": "2016-03-13T12:52:32.123Z",
                "bookingClassCode": "bookingClassCode2",
                "serviceLevel": "serviceLevel6",
                "carrier": {
                  "code": "code0",
                  "name": "name2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "flightNumber": "flightNumber0",
                "codeshare": {
                  "operatingCarrier": {
                    "code": "code8",
                    "name": "name0",
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  "operatingFlightNumber": "operatingFlightNumber2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "id": "id0",
                "origin": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "destination": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "departureTime": "2016-03-13T12:52:32.123Z",
                "arrivalTime": "2016-03-13T12:52:32.123Z",
                "bookingClassCode": "bookingClassCode2",
                "serviceLevel": "serviceLevel6",
                "carrier": {
                  "code": "code0",
                  "name": "name2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "flightNumber": "flightNumber0",
                "codeshare": {
                  "operatingCarrier": {
                    "code": "code8",
                    "name": "name0",
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  "operatingFlightNumber": "operatingFlightNumber2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              }
            ],
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "pnr": "pnr2",
        "itineraryType": "ONE_WAY",
        "passengers": [
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "middleName": "middleName6",
            "namePrefix": "namePrefix0",
            "nameSuffix": "nameSuffix2",
            "dateOfBirth": "2016-03-13",
            "gender": "MALE",
            "id": "id8",
            "type": "type2",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "middleName": "middleName6",
            "namePrefix": "namePrefix0",
            "nameSuffix": "nameSuffix2",
            "dateOfBirth": "2016-03-13",
            "gender": "MALE",
            "id": "id8",
            "type": "type2",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "itinerary": [
          {
            "journeySegment": "MULTI_CITY_9",
            "legs": [
              {
                "id": "id0",
                "origin": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "destination": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "departureTime": "2016-03-13T12:52:32.123Z",
                "arrivalTime": "2016-03-13T12:52:32.123Z",
                "bookingClassCode": "bookingClassCode2",
                "serviceLevel": "serviceLevel6",
                "carrier": {
                  "code": "code0",
                  "name": "name2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "flightNumber": "flightNumber0",
                "codeshare": {
                  "operatingCarrier": {
                    "code": "code8",
                    "name": "name0",
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  "operatingFlightNumber": "operatingFlightNumber2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "id": "id0",
                "origin": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "destination": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "departureTime": "2016-03-13T12:52:32.123Z",
                "arrivalTime": "2016-03-13T12:52:32.123Z",
                "bookingClassCode": "bookingClassCode2",
                "serviceLevel": "serviceLevel6",
                "carrier": {
                  "code": "code0",
                  "name": "name2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "flightNumber": "flightNumber0",
                "codeshare": {
                  "operatingCarrier": {
                    "code": "code8",
                    "name": "name0",
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  "operatingFlightNumber": "operatingFlightNumber2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "id": "id0",
                "origin": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "destination": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "departureTime": "2016-03-13T12:52:32.123Z",
                "arrivalTime": "2016-03-13T12:52:32.123Z",
                "bookingClassCode": "bookingClassCode2",
                "serviceLevel": "serviceLevel6",
                "carrier": {
                  "code": "code0",
                  "name": "name2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "flightNumber": "flightNumber0",
                "codeshare": {
                  "operatingCarrier": {
                    "code": "code8",
                    "name": "name0",
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  "operatingFlightNumber": "operatingFlightNumber2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              }
            ],
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "journeySegment": "MULTI_CITY_9",
            "legs": [
              {
                "id": "id0",
                "origin": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "destination": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "departureTime": "2016-03-13T12:52:32.123Z",
                "arrivalTime": "2016-03-13T12:52:32.123Z",
                "bookingClassCode": "bookingClassCode2",
                "serviceLevel": "serviceLevel6",
                "carrier": {
                  "code": "code0",
                  "name": "name2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "flightNumber": "flightNumber0",
                "codeshare": {
                  "operatingCarrier": {
                    "code": "code8",
                    "name": "name0",
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  "operatingFlightNumber": "operatingFlightNumber2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "id": "id0",
                "origin": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "destination": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "departureTime": "2016-03-13T12:52:32.123Z",
                "arrivalTime": "2016-03-13T12:52:32.123Z",
                "bookingClassCode": "bookingClassCode2",
                "serviceLevel": "serviceLevel6",
                "carrier": {
                  "code": "code0",
                  "name": "name2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "flightNumber": "flightNumber0",
                "codeshare": {
                  "operatingCarrier": {
                    "code": "code8",
                    "name": "name0",
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  "operatingFlightNumber": "operatingFlightNumber2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "id": "id0",
                "origin": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "destination": {
                  "country": "country8",
                  "name": "name4",
                  "iataCode": "iataCode0",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "departureTime": "2016-03-13T12:52:32.123Z",
                "arrivalTime": "2016-03-13T12:52:32.123Z",
                "bookingClassCode": "bookingClassCode2",
                "serviceLevel": "serviceLevel6",
                "carrier": {
                  "code": "code0",
                  "name": "name2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "flightNumber": "flightNumber0",
                "codeshare": {
                  "operatingCarrier": {
                    "code": "code8",
                    "name": "name0",
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  "operatingFlightNumber": "operatingFlightNumber2",
                  "exampleAdditionalProperty": {
                    "key1": "val1",
                    "key2": "val2"
                  }
                },
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              }
            ],
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "lodgingData": [
      {
        "bookingReference": "bookingReference0",
        "groupName": "groupName8",
        "groupCode": "groupCode2",
        "brandName": "brandName4",
        "brandCode": "brandCode0",
        "checkInDate": "2016-03-13",
        "checkOutDate": "2016-03-13",
        "numberOfGuests": 128,
        "guests": [
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "property": {
          "name": "name8",
          "code": "code6",
          "address": {
            "streetAddress1": "streetAddress10",
            "streetAddress2": "streetAddress20",
            "officeBoxNumber": "officeBoxNumber2",
            "locality": "locality6",
            "region": "region2",
            "postalCode": "postalCode8",
            "country": "country0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "email": "email8",
          "phone": {
            "phoneNumber": "phoneNumber0",
            "isPhoneVerified": false,
            "phoneCountryCode": "phoneCountryCode8",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "rooms": [
          {
            "id": "id0",
            "roomType": "roomType0",
            "bedType": "bedType0",
            "description": "description0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "id": "id0",
            "roomType": "roomType0",
            "bedType": "bedType0",
            "description": "description0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "bookingReference": "bookingReference0",
        "groupName": "groupName8",
        "groupCode": "groupCode2",
        "brandName": "brandName4",
        "brandCode": "brandCode0",
        "checkInDate": "2016-03-13",
        "checkOutDate": "2016-03-13",
        "numberOfGuests": 128,
        "guests": [
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "property": {
          "name": "name8",
          "code": "code6",
          "address": {
            "streetAddress1": "streetAddress10",
            "streetAddress2": "streetAddress20",
            "officeBoxNumber": "officeBoxNumber2",
            "locality": "locality6",
            "region": "region2",
            "postalCode": "postalCode8",
            "country": "country0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "email": "email8",
          "phone": {
            "phoneNumber": "phoneNumber0",
            "isPhoneVerified": false,
            "phoneCountryCode": "phoneCountryCode8",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "rooms": [
          {
            "id": "id0",
            "roomType": "roomType0",
            "bedType": "bedType0",
            "description": "description0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "id": "id0",
            "roomType": "roomType0",
            "bedType": "bedType0",
            "description": "description0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "autoRentalData": [
      {
        "bookingReference": "bookingReference8",
        "vehicle": {
          "description": "description6",
          "vehicleType": "vehicleType4",
          "manufacturer": "manufacturer0",
          "model": "model4",
          "numDoors": 174,
          "passengerCapacity": 100,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "isSimilarModelAllowed": false,
        "unlimitedMiles": false,
        "drivers": [
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "givenName": "givenName2",
            "familyName": "familyName6",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "companyName": "companyName8",
        "pickupTime": "2016-03-13T12:52:32.123Z",
        "returnTime": "2016-03-13T12:52:32.123Z",
        "pickupLocation": null,
        "returnLocation": null,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "rewards": [
    {
      "amountEarned": 158,
      "rewardProgram": "rewardProgram8",
      "rewardName": "rewardName6",
      "description": "description0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "amountEarned": 158,
      "rewardProgram": "rewardProgram8",
      "rewardName": "rewardName6",
      "description": "description0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "amountEarned": 158,
      "rewardProgram": "rewardProgram8",
      "rewardName": "rewardName6",
      "description": "description0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

