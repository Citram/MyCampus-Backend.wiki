## Tested feature: __Query event list feature__
**Tester**: Sofia Dieguez

**Hardware Specifications**
* Model: Lenovo YOGA 920-13IKB
* CPU: Intel(R) Core(TM) i7-8550U
* Memory: 16.0 GB

**Operating System Specification**:
* OS: Microsoft Windows Home
* Version: 10.0.18363

**Additional Comments**:
The search bar **only** outputs the results of matching strings in the **event title**. (I.e. it will not output any matches from the event description/ attributes)

**List of events in the "All Events" tab:**

1. NOICEE
2. aifos
3. Movie
4. Chickenlol
5. ECSE428
6. test1
7. 123changess

### Browser 1: **Chrome**
| Searched string | Events displayed |
| ---------- | -------------|
|  a       | aifos, 123changess  | 
|  x      | N/A  |
|  O      | NOICEE, aifos, Movie, Chickenlol|
|  o      | NOICEE, aifos, Movie, Chickenlol|
|  ECSE428     | ECSE428|

### Browser 2: **Internet Explorer**
| Searched string | Events displayed |
| ---------- | -------------|
|  a       | aifos, 123changess  | 
|  x      | N/A  |
|  O      | NOICEE, aifos, Movie, Chickenlol|
|  o      | NOICEE, aifos, Movie, Chickenlol|
|  ECSE428     | ECSE428|


### Browser 3: **Firefox**
| Searched string | Events displayed |
| ---------- | -------------|
|  a       | aifos, 123changess  | 
|  x      | N/A  |
|  O      | NOICEE, aifos, Movie, Chickenlol|
|  o      | NOICEE, aifos, Movie, Chickenlol|
|  ECSE428     | ECSE428|

## Tested feature: __Edit event feature__
**Tester**: Sofia Dieguez

**Hardware Specifications**
* Model: Lenovo YOGA 920-13IKB
* CPU: Intel(R) Core(TM) i7-8550U
* Memory: 16.0 GB

**Operating System Specification**:
* OS: Microsoft Windows Home
* Version: 10.0.18363

**Additional Comments**:

A **success** refers to a change that persisted after edit form submission and page reload.

A **failure** refers to a change that did not persist after edit form submission and page reload.

The _3 editable attributes_ of an event are: event name, event description and event fee.

### Browser 1: **Chrome**
| Event Name | Field to Edit | Before Edit | Desired modification|Result|
| ---------- | ------------- | ----------- |----------- |------|
|  sof       | Event Name    |sof          |sofia       |Success|
|  sofia      | Event Description  |test |TEST|Success|
|  sofia      | Fee|10.000|20.000|Success|
|  sofia      | Fee|10.000|30|Success|

### Browser 2: **Internet Explorer**
| Event Name | Field to Edit | Before Edit | Desired modification|Result|
| ---------- | ------------- | ----------- |----------- |------|
|  SOFIA| Event Name    |SOFIA|aifos|Success|
|  aifos| Event Description  |TEST|tset|Success|
|  aifos| Fee|0.000|101.000|Success|
|  aifos| Fee|101.000|100|Success|

### Browser 3: **Firefox**
| Event Name | Field to Edit | Before Edit | Desired modification|Result|
| ---------- | ------------- | ----------- |----------- |------|
|  sofia      | Event Name    |sofia         |SOFIA|Success|
|  SOFIA| Event Description  |TEST|TEST123|Success|
|  SOFIA| Fee|30.000|3000.000|Success|
|  SOFIA| Fee|10.000|0000|Success|

## **Join event feature**
**Tester**: Sofia Dieguez

**Hardware Specifications**
* Model: Lenovo YOGA 920-13IKB
* CPU: Intel(R) Core(TM) i7-8550U
* Memory: 16.0 GB

**Operating System Specification**:
* OS: Microsoft Windows Home
* Version: 10.0.18363

**Additional Comments**:

A **success** refers to the user successfully joining an event. I.e. The number of attendees grows after clicking the "Join" button

A **failure** refers to the user unsuccessfully joining an event. I.e.: The number of attendees is left unchanged after clicking the "Join" button 

### Browser 1: **Chrome**

| Event Name | Attendees before joining | Attendees after joining |Result|
| ---------- | ------------- | ----------- |------|
|  Test11      | 4| 5|Success|
|  Test21|2| 3|Success|
|  Test31| 1| 2|Success|

Comments: When clicking on "join",  
### Browser 2: **Internet Explorer**

| Event Name | Attendees before joining | Attendees after joining |Result|
| ---------- | ------------- | ----------- |------|
|  Test12     | 1| 2|Success|
|  Test22| 3| 4|Success|
|  Test32| 2| 3|Success|

### Browser 3: **Firefox**

| Event Name | Attendees before joining | Attendees after joining |Result|
| ---------- | ------------- | ----------- |------|
|  Test13      | 4| 5|Success|
|  Test23| 1| 2|Success|
|  Test33| 2| 3|Succes|

## **Leave event feature**
**Tester**: Yi Heng Liu

**Hardware Specifications**
* Model: Dell XPS-13 7390 2-in-1
* CPU: Intel(R) Core(TM) i7-1065G7
* Memory: 16.0 GB

**Operating System Specification**:
* OS: Microsoft Windows 10 Home
* Version: 10.0.18363 Build 18363

### Browser 1: **Chrome**
### Browser 2: **Internet Explorer**
### Browser 3: **Firefox**