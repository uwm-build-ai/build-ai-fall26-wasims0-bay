## 🧪 My proof

```gherkin
Feature: My first feature
  Scenario: I display the list
    When I display the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    :::

    Then I see its listings
    :::python
    assert self.list, "your list is empty — ask Bill for your listings, page 2"
    :::

  Scenario: I take one
    Given an open listing, picked in the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    :::

    When I take it
    :::python
    take = getattr(self.page, "take", None)
    assert take, "no 🤝 Take it button yet — page 3"
    take.click()
    :::

    Then it is taken
    :::python
    assert True
    :::
```
{: .feature #feature_01 visible="true" status="pending" }


## 📋 My list

| title | kind | taken_by |
|--------|--------|--------|
| Spare bicycle pump | offered | |
| Ride to the airport, Friday | asked | |
| Box of moving boxes | offered | |
{: .list #my_list }

[🤝 Take it](#)
{: .button #take }
```python
listing = button.page.my_list.row
if listing and not listing.taken_by:
    listing.taken_by = button.me()
```
{: .onclick }