# The Game Model
The game model and game logic is built up around indicators and participants decisions, and the score which is based on these factors. There are four indicators: air temperature, comfort level, CO2 emissions and GDP. Each role has two decisions: energy subsidies and investment in renewable energy. The score is a combination of three factors: social score, econimic score and environmental score. The indicators have an initial values defined by the developer and they change during the simulation based on participants decisions. The score is then calculated based on these indicators. The indicators and the score are calculated on a monthly basis. 

## The Spread Sheet

The game logic is defined in this spread sheet. At the left hand side all the indicators, decisions and scores are listed for each role as well as some auxiliary values. Furthermore a list of constants has been defined. (Reference to screenshot) The constants are defined manually while the auxiliary values are calculated based on indicators and decisions. 

Along the X-axis we have the time with each column representing one month. The initial values for the indicators are defined manually. These columns are marked by a yellow colour. For comfort level, CO2 emissions and GDP this is just the very first value while for air temperature these are the values for the first year. (Reference to screenshot)

The rest of the indicators are calculated based on previous values and the decisions and/or the auxiliary values. For instance it can be seen how the value for GDP for role EAST for the second month is calculated based on the value of the previous month, the value of the two decisions, one auxiliary value and five of the constants. (reference to screenshot)

The two roles share the score,  meaning that they have to cooperate. The scores are calculated based on the value of the indicators that month as well as as a benchmark based on the initial value of the indicators. For instance the social score for the second month is calculated based on the comfort level of EAST and the comfort level for WEST and the benchmark which is sum of the initial comfort levels of EAST and WEST. (reference to screenshot) The combined score is the average of the three score factors: social, environmental and economic score. 

## Implementation
The game logic has been implemented in the game based on the spread sheet. There are four files that define the game logic. They are located in the [gamelogic folder](https://github.com/Tokni/REEEMgame-local/tree/Develope/ServerModel/gamelogic)gic). 

