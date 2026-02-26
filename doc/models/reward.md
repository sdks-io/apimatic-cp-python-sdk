
# Reward

Rewards that will be earned by a buyer post-purchase.

*This model accepts additional fields of type Any.*

## Structure

`Reward`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_earned` | `int` | Required | Number of reward type earned, i.e. number of points.<br><br>**Constraints**: `>= 0` |
| `reward_program` | `str` | Required | Name of reward program that buyer is earning rewards with. |
| `reward_name` | `str` | Required | Name of type of reward, i.e. "Points". |
| `description` | `str` | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "amountEarned": 1325,
  "rewardProgram": "Air Rewards",
  "rewardName": "Points",
  "description": "Earn 1,325 Air Points per member",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

