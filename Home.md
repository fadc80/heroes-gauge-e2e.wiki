### Overview

[Gauge][1] is a [BDD][2] — Behavior-driven development — automation tool for creating [E2E tests][3] using business language. These tests differ from those created directly with [Protractor][4] which use plain [Typescript][5] code. Let's understand why comparing what a test specification looks like using each strategy:

#### Protractor version

```
describe('Dashboard Heroes Search', () => {

  beforeAll(() => browser.get('/dashboard'));

  it(`Search Matching One Hero`, async () => {
    getPageElements().searchBox.sendKeys('Narco');
    expect(getPageElements().searchResults.count()).toBe(1);
    expect(getPageElements().searchResults.get(0).toEqual("Narco");
  });
});
```	

The major drawback of this E2E test strategy is that it requires programming skills. In fact, it also uses a BDD approach as Gauge does, but high level behaviour descriptions and test drive code are mixed in. Therefore, it is not so clear as it could be. 

Note _getPageElements_ in the above example is an utility function that find HTML elements, such as _searchBox_ and _searchResults_. Its implementation was supressed to reduce complexity. 

#### Gauge version

```
Dashboard Heroes Search
=======================

As manager of a heroes agency

Scenario 1: Search Matching One Hero
------------------------------------

* I type "Narco" on the search field
* Then I see "1" heroes on the search's result
* The search's result contains "Narco"
```

As the Gauge version only uses [Markdown][6] and business language, test specification like this can be written by non programmers. Even not knowing details about Gauge Test Specifications, it is pretty straightforward to get what is the purpose of the test. By other hand, there is no magic. You still have to teach Gauge what steps like _I type "Narco" on the search field_ means. 

At this point, maybe you are saying to yourself  —  so, there is no difference at all. However, here the implementation code is somehow hidden. In realty, it is defined separately using a [Gauge Language Runner][7]. Therefore, test specifications are just test specifications and, consequentlty, much more clear. 

See [Why Gauge][8] for a more complete list of reasons to use it.

[1]:https://gauge.org
[2]:https://en.wikipedia.org/wiki/Behavior-driven_development
[3]:https://www.techopedia.com/definition/7035/end-to-end-test
[4]:http://www.protractortest.org
[5]:https://pt.wikipedia.org/wiki/TypeScript
[6]:https://daringfireball.net/projects/markdown/syntax
[7]:https://docs.gauge.org/plugins.html#language-reporting-plugins
[8]:https://docs.gauge.org/longstart.html#why-gauge
