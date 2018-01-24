# The Game Model
The game model and game logic is built up around indicators and participants decisions, and the score which is based on these factors. There are four indicators:
1. Air temperature
1. Comfort level
1. CO2 emissions
1. GDP

Each role has two decisions: 
* Energy subsidies
* Investments in renewable energy

The score is a combination of three factors:
* Social score
* Economic score
* Environmental score

The indicators have an initial values defined by the developer and they change during the simulation based on participants decisions. The score is then calculated based on these indicators. The indicators and the score are calculated on a monthly basis. 

## The Spreadsheet

The game logic is defined in this spreadsheet (add link to spreadsheet). At the left hand side all the indicators, decisions and scores are listed for each role as well as some auxiliary values. Furthermore a list of constants has been defined. The constants are defined manually while the auxiliary values are calculated based on indicators and decisions. 

Along the X-axis we have the time with each column representing one month. The initial values for the indicators are defined manually. These columns are marked by a yellow colour in the image below. For comfort level, CO2 emissions and GDP this is just the very first value while for air temperature these are the values for the first year. 

[[/images/manuallyAddedData.PNG|spreadsheet]]

The rest of the indicators are calculated based on previous values and the decisions and/or the auxiliary values. For instance it can be seen how the value for GDP for role EAST for the second month is calculated based on the value of the previous month, the value of the two decisions, one auxiliary value and five of the constants. The images below show how this is calculated in the spreadsheet. 

[[/images/GDP_calc1.PNG|spreadsheet]] [[/images/GDP_calc2.PNG|spreadsheet]]

The two roles share the score,  meaning that they have to cooperate. The scores are calculated based on the value of the indicators that month as well as as a benchmark based on the initial value of the indicators. For instance the social score for the second month is calculated based on the comfort level of EAST and the comfort level for WEST and the benchmark which is sum of the initial comfort levels of EAST and WEST. The image below shows a screenshot of this calculation. The combined score is the average of the three score factors: social, environmental and economic score. 

[[/images/calcSocial.PNG|spreadsheet]]

## Implementation
The game logic has been implemented in the game based on the spreadsheet. There are four files that define the game logic:
*  availableData.ts contains the indicators the auxiliary values and the constants
*  decision.ts contains the decisions
*  keyPerformanceIndicators.ts contains the score 
*  mainGameLogic.ts contains functions for binding it all together. 

They are located in the [gamelogic folder](https://github.com/Tokni/REEEMgame-local/tree/master/ServerModel/gamelogic). The initial values of the indicators are defined in the file [Overlay.ts](https://github.com/Tokni/REEEMgame-local/tree/master/ServerModel/Overlay.ts).


The calculations of indicators and scores are the same as in the spreadsheet. For instance looking at how the GDP is calculated again it can be observed that five constants are used and these correspond to the constants defined in the spreadsheet. Going into the _CalculateValue_ function the first three variables: _gdpLastMonth_, _energySubsidiesLastMonth_ and _investmentInRenewableLastMonth_, are the GDP from last month and the value of the two decisions. The auxiliary value, _sixMonthMinComfort_, called _6 month min avg hous temp comfort_ in the spreadsheet, is then calculated. Using these values the GDP is calculated as in the spreadsheet. The function can be seen in the screenshot below. 

```javascript
export class GDPperPerson extends AvailableData {
    protected m_name = "GDPperPerson";

    private subsidiesImpactOnNextYearsGDP: number = -0.00002;
    private renewInvestImpactOnNextYearsGDP: number = -0.00002;
    private sixMonthMinComfortImpactOnGDP: number = 0.0001;
    private sixMonthMinComfortImpactOnGDPthreshold: number = 80;
    private defaultGrowth: number = 0.002;
    
    private maxPastMonths: number = 6;

    CalculateValue(month: number, energySubsidies: EnergySubsidies, investmentInRenewables: InvestmentInRenewables,
        comfortableHousingTemperature: ComfortableHousingTemperature) {
        let gdpLastMonth = this.getMonthsValue(month - 1);
        let energySubsidiesLastMonth = energySubsidies.GetMonthsDecision(month - 1);
        let investmentInRenewableLastMonth = investmentInRenewables.GetMonthsDecision(month - 1);
        let fromMonth = ((month) > this.maxPastMonths) ? (month) - this.maxPastMonths : 0;
        let sixMonthMinComfort = comfortableHousingTemperature.GetPastMinimum(fromMonth, month - 1);
        let gdpValue = gdpLastMonth * (1 + energySubsidiesLastMonth * this.subsidiesImpactOnNextYearsGDP
            + investmentInRenewableLastMonth * this.renewInvestImpactOnNextYearsGDP
            + (sixMonthMinComfort - this.sixMonthMinComfortImpactOnGDPthreshold) * this.sixMonthMinComfortImpactOnGDP)
            * (1 + this.defaultGrowth);
        this.valuePush = gdpValue;
    }
}
```

Looking at how the social score is calculated it can again be observed how this is the same as in the spreadsheet. The benchmark has been hardcoded in the code but is the same as in the spreadsheet. It can then be seen how the calculations are carried out using the _comfortableHousingTemperature_, which is called _comfort level_ in the spreadsheet. The code for the calculations is listed below.

``` javascript
export class SocialKPI extends KeyPerformanceIndicators {

    private benchmark: number = 100;

    CalculateScore(month: number, comfortableHousingTemperature: Array<ComfortableHousingTemperature>) {
        let calculatedSum = 0;
        for (var organizationID = 0; organizationID <= 1; organizationID++) {
            calculatedSum += comfortableHousingTemperature[organizationID].getMonthsValue(month);
        }
        let calculatedScore = calculatedSum / this.benchmark * this._multiplier;
        let score = calculatedScore > 100 ? 100 : (calculatedScore < 0 ? 0 : calculatedScore);
        this.scorePush = score;
    }
}
```

# How to Change the Model

Changing the model can be divided into three stages:
* Modifying variables
* Modifying calculations
* Introducing new indicators or scores

# Modifying Variables

The first and most straightforward way of changing the model is to modify constants or the initial values of the indicators. The constants in the bottom of the spreadsheet are located in the different classes of _AvailableData.ts_. These can be modified to change how the indicators change during the simulation. The initial values of the indicators are located in the file _Overlay.ts_ as mentioned before. The data in _Overlay.ts_ is structured using JSON. The file contains data for every country, while the spreadsheet only lists the data for the countries of the two roles where EAST is Bulgaria and WEST is the Netherlands. The data from the code for Bulgaria is listed below along with the screenshot from the spreadsheet. _CO2 emissions_ from the spreadsheet corresponds to _emissionsCO2_, _comfort level_ corresponds to _housing_ and _GDP_ corresponds to _GDP_. The temperature in the spreadsheet is listed from June to June while in the code is listed from January to January. This initial data can be modified by modifying the numbers in the file. The code also contains data for drawing the country on the map, which the spreadsheet does not. 

```
{ "type": "Feature", "id": "BGR", "properties": { "name": "Bulgaria", "emisionsCO2": { value: 5.4, east: 50, west: 50 }, "housing": 30, "GNP": 17512, "temp": [-0.6, 0.4, 3.9, 8.8, 13.6, 17.3, 19.6, 19.3, 15.9, 11.0, 5.6, 1.3], "neighboors": ["ROU", "TUR", "GRC", "MKD", "SRB"] }, "geometry": { "type": "Polygon", "coordinates": [[[22.65715, 44.234923], [22.944832, 43.823785], [23.332302, 43.897011], [24.100679, 43.741051], [25.569272, 43.688445], [26.065159, 43.943494], [27.2424, 44.175986], [27.970107, 43.812468], [28.558081, 43.707462], [28.039095, 43.293172], [27.673898, 42.577892], [27.99672, 42.007359], [27.135739, 42.141485], [26.117042, 41.826905], [26.106138, 41.328899], [25.197201, 41.234486], [24.492645, 41.583896], [23.692074, 41.309081], [22.952377, 41.337994], [22.881374, 41.999297], [22.380526, 42.32026], [22.545012, 42.461362], [22.436595, 42.580321], [22.604801, 42.898519], [22.986019, 43.211161], [22.500157, 43.642814], [22.410446, 44.008063], [22.65715, 44.234923]]] } },
```
[[/images/manuallyAddedData.PNG|spreadsheet]]

## Modifying Calculations

Another way to change the model is to modify the calculations of the indicators and scores. The indicators are calculated using the _CalculateValue_ functions in the file _availableData.ts_. These functions, or the auxiliary functions, can be modified to change the development of the indicators over time. The code below shows the _CalculateValue_ function for GDP. To change how GDP is calculate the definition of _gdpValue_ can be modified in the function below.

```javascript
CalculateValue(month: number, energySubsidies: EnergySubsidies, investmentInRenewables: InvestmentInRenewables,
    comfortableHousingTemperature: ComfortableHousingTemperature) {
    let gdpLastMonth = this.getMonthsValue(month - 1);
    let energySubsidiesLastMonth = energySubsidies.GetMonthsDecision(month - 1);
    let investmentInRenewableLastMonth = investmentInRenewables.GetMonthsDecision(month - 1);
    let fromMonth = ((month) > this.maxPastMonths) ? (month) - this.maxPastMonths : 0;
    let sixMonthMinComfort = comfortableHousingTemperature.GetPastMinimum(fromMonth, month - 1);
    let gdpValue = gdpLastMonth * (1 + energySubsidiesLastMonth * this.subsidiesImpactOnNextYearsGDP
        + investmentInRenewableLastMonth * this.renewInvestImpactOnNextYearsGDP
        + (sixMonthMinComfort - this.sixMonthMinComfortImpactOnGDPthreshold) * this.sixMonthMinComfortImpactOnGDP)
        * (1 + this.defaultGrowth);
    this.valuePush = gdpValue;
}
```

The scores are calculated using the _CalculateScore_ functions in the file _keyPerformanceIndicators.ts_. These functions can be modified to change how the score is defined based on the indicators. The code below shows the _CalculateScore_ function for social score. To change how the social score is defined, the definition of _score_ can be modified in this function. 

```javascript
CalculateScore(month: number, comfortableHousingTemperature: Array<ComfortableHousingTemperature>) {
    let calculatedSum = 0;
    for (var organizationID = 0; organizationID <= 1; organizationID++) {
        calculatedSum += comfortableHousingTemperature[organizationID].getMonthsValue(month);
    }
    let calculatedScore = calculatedSum / this.benchmark * this._multiplier;
    let score = calculatedScore > 100 ? 100 : (calculatedScore < 0 ? 0 : calculatedScore);
    this.scorePush = score;
}
```

## Introducing New Indicators or Scores
The final way the model can be changed is to introduce new indicators or score factors. This is somewhat more complicated and requires more work. 