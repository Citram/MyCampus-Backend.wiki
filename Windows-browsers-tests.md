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

A **success** refers to the user successfully joining an event. I.e. The "join" button that was clicked changes to "unjoin".

A **failure** refers to the user unsuccessfully joining an event. I.e.: the "join" button that was clicked remains: the user was unable to join the event.

### Browser 1: **Chrome**

| Event Name | Button status before joining | Button status after joining |Result|
| ---------- | ------------- | ----------- |------|
|  Test11      | Join   | Join |Failure|
|  Test21|Join   | Join |Failure|
|  Test31| Join   | Join |Failure|

### Browser 2: **Internet Explorer**

| Event Name | Button status before joining | Button status after joining |Result|
| ---------- | ------------- | ----------- |------|
|  Test12     | Join   | Join |Failure|
|  Test22| Join   | Join |Failure|
|  Test32| Join   | Join |Failure|

### Browser 3: **Firefox**

| Event Name | Button status before joining | Button status after joining |Result|
| ---------- | ------------- | ----------- |------|
|  Test13      | Join   | Join |Failure|
|  Test23| Join   | Join |Failure|
|  Test33| Join   | Join |Failure|

## **Leave event feature**
**Tester**: Yi Heng Liu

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