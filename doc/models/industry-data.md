
# Industry Data

Industry specific data required based on agreements between merchant and acquirers and for fraud detection.

*This model accepts additional fields of type Any.*

## Structure

`IndustryData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `airline_data` | [`List[AirlineIndustryData]`](../../doc/models/airline-industry-data.md) | Optional | - |
| `lodging_data` | [`List[LodgingIndustryData]`](../../doc/models/lodging-industry-data.md) | Optional | - |
| `auto_rental_data` | [`List[AutoRentalIndustryData]`](../../doc/models/auto-rental-industry-data.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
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
    },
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
}
```

