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

The __3 editable attributes__ of an event are: event name, event description and event fee.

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

## **Leave event feature**
**Tester**: Sofia Dieguez

**Hardware Specifications**
* Model: Lenovo YOGA 920-13IKB
* CPU: Intel(R) Core(TM) i7-8550U
* Memory: 16.0 GB

**Operating System Specification**:
* OS: Microsoft Windows Home
* Version: 10.0.18363

### Browser 1: **Chrome**
### Browser 2: **Internet Explorer**
### Browser 3: **Firefox**

## **Join event feature**
**Tester**: 

**Hardware Specifications**
* Model: 
* CPU: 
* Memory: 

**Operating System Specification**:
* OS:
* Version: 

### Browser 1: **Chrome**
### Browser 2: **Internet Explorer**
### Browser 3: **Firefox**