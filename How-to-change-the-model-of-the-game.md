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

They are located in the [gamelogic folder](https://github.com/Tokni/REEEMgame-local/tree/Develope/ServerModel/gamelogic) (update to master branch when ready). The initial values of the indicators are defined in the file [Overlay.ts](https://github.com/Tokni/REEEMgame-local/tree/Develope/ServerModel/Overlay.ts).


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

Changing the model can be separated into three stages:
* Modifying variables
* Modifying calculations
* Introducing new indicators or scores

The first and most straightforward way of changing the model is to modify constants or the initial values of the indicators. The constants in the bottom of the spreadsheet are located in the different classes of _AvailableData.ts_. These can be modified to change how the indicators change during the simulation. The initial values of the indicators, which in the spreadsheet are marked by a yellow colour in the first screenshot, are located in the file _Overlay.ts_ as mentioned before. 

``` javascript
export var overlayInit: any = {
    "type": "FeatureCollection", "features": [
        { "type": "Feature", "id": "AUT", "properties": { "name": "Austria", "emisionsCO2": { value: 7.4, east: 50, west: 50 }, "housing": 50, "GNP": 47824, "temp": [-2.6, -1.3, 2.5, 6.4, 11.6, 14.6, 16.6, 16.1, 12.3, 7.4, 1.8, -1.5], "neighboors": [] }, "geometry": { "type": "Polygon", "coordinates": [[[16.979667, 48.123497], [16.903754, 47.714866], [16.340584, 47.712902], [16.534268, 47.496171], [16.202298, 46.852386], [16.011664, 46.683611], [15.137092, 46.658703], [14.632472, 46.431817], [13.806475, 46.509306], [12.376485, 46.767559], [12.153088, 47.115393], [11.164828, 46.941579], [11.048556, 46.751359], [10.442701, 46.893546], [9.932448, 46.920728], [9.47997, 47.10281], [9.632932, 47.347601], [9.594226, 47.525058], [9.896068, 47.580197], [10.402084, 47.302488], [10.544504, 47.566399], [11.426414, 47.523766], [12.141357, 47.703083], [12.62076, 47.672388], [12.932627, 47.467646], [13.025851, 47.637584], [12.884103, 48.289146], [13.243357, 48.416115], [13.595946, 48.877172], [14.338898, 48.555305], [14.901447, 48.964402], [15.253416, 49.039074], [16.029647, 48.733899], [16.499283, 48.785808], [16.960288, 48.596982], [16.879983, 48.470013], [16.979667, 48.123497]]] } },
        { "type": "Feature", "id": "BEL", "properties": { "name": "Belgium", "emisionsCO2": { value: 8.4, east: 10, west: 90 }, "housing": 50, "GNP": 43992, "temp": [1.6, 2.1, 5.0, 7.6, 11.7, 14.6, 16.5, 16.4, 13.8, 9.9, 5.3, 3.0], "neighboors": [] }, "geometry": { "type": "Polygon", "coordinates": [[[3.314971, 51.345781], [4.047071, 51.267259], [4.973991, 51.475024], [5.606976, 51.037298], [6.156658, 50.803721], [6.043073, 50.128052], [5.782417, 50.090328], [5.674052, 49.529484], [4.799222, 49.985373], [4.286023, 49.907497], [3.588184, 50.378992], [3.123252, 50.780363], [2.658422, 50.796848], [2.513573, 51.148506], [3.314971, 51.345781]]] } },
.
.
.
```