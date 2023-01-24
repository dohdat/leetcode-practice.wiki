**Common agile development terms**

1 story point = 1 day/work

1 PI (Program Increment) is 3 months

1 sprint is 2 weeks

### Hardening cycle

A Hardening Sprint is defined as a sprint focused on “catching up” on technical test debt and readying a Scrum-produced release. In this case, it typically `focuses on completing testing activities such as integration, system, and full regression testing`. 


---
**What is a user story?**

A user story is the smallest unit of work in an agile framework.

**What is an epic?**

Epics are large bodies of work that can be broken down into a number of smaller tasks (called stories).
___
## Things to check before MR


* **Params/returns** for all the functions that I added?

* Create **Unit tests** for all the js files?

* Use **gettext()** for string
```javascript
const thresholdType = configSettingsModel.get('threshold_config_is_aggregate') ? gettext('Aggregate') : gettext('Entity'); 
const title = sprintf(gettext('Preview %(thresholdType)s Thresholds'), { thresholdType });
```

* If there are text areas, calling APIs, make sure to add debounce function to reduce REST calls. 
* Remove unused comments 

---

Chrome debug is corrupted?

https://github.com/natkuhn/Chrome-debug/
___
## Terms

**KPI:**  Key Performance Indicator
  
**Types of KPI Source:**
- Ad hoc Search: define your own search to retrieve portion of data.
- Data Model: Use Splunk Data Models to define a search.
- Shared Base Search: Use a shared base search configuration to define a search.

How to re-run a pipeline?

![image](https://user-images.githubusercontent.com/30649150/211437705-3753a0e8-72f8-49ee-b81c-ce254119209f.png)

**Merge branch with develop?**

* checkout develop
* pull
* checkout target branch
* merge develop 
* resolve any conflicts
* sync

**Asked to revert to develop/branch**

```
git checkout <target_branch> <file_name>

git checkout develop apps/itsi/appserver/static/js/components/servicedefinition/kpi/alerting/KpiAlertingToggleControl.test.js
```

___

## [Front End](https://github.com/dohdat/leetcode-practice/blob/main/MyNotes/FrontEnd.md) 

## [Unit Testing](https://github.com/dohdat/leetcode-practice/blob/main/MyNotes/UnitTesting.md)

## [Back End](https://github.com/dohdat/leetcode-practice/blob/main/MyNotes/BackEnd.md)

[Cold Turkey Pro](https://github.com/arv-anshul/ColdTurkeyBlocker-Pro)
