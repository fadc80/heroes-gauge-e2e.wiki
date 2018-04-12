[Gauge][1] is a [BDD][2] agnostic testing automation tool. It can be used for creating [E2E tests][3]. These tests differ from those created directly with [Protractor][4] which use plain [Typescript][5] code. Let's understand why comparing what a test specification looks like using each approach:

#### Protractor

```typescript
describe('Dashboard Heroes Search', () => {

  beforeAll(() => browser.get('/dashboard'));

  it(`Search Matching One Hero`, async () => {
    getPageElements().searchBox.sendKeys('Narco');
    expect(getPageElements().searchResults.count()).toBe(1);
    expect(getPageElements().searchResults.get(0).toEqual("Narco");
  });
});
```	
A major drawback of this approach is it requires programming skills. Imagine how hard it would be to talk to our clients about such specifications. In fact, it also uses a BDD approach, but high level behaviour descriptions and test drive code are mixed in.

#### Gauge

```Marko
Dashboard Heroes Search
=======================

As manager of a heroes agency

Scenario 1: Search Matching One Hero
------------------------------------

* I type "Narco" on the search field
* Then I see "1" heroes on the search's result
* The search's result contains "Narco"
```
As the Gauge version only uses [Markdown][6], test specifications can be written by non programmers. It is pretty straightforward to get the purpose of the above test. By other hand, there is no magic. You still have to teach Gauge to execute steps like `I type "Narco" on the search field`. 

At this point, maybe you are  saying to yourself  —  so, there is no difference at all. However, it is important to note that using the Gauge approach implementation code is somehow hidden. Therefore, test specifications are just test specifications and, consequently, much more clear. 

See [Why Gauge][8] for a more complete list of reasons to use it.

[1]:https://gauge.org
[2]:https://en.wikipedia.org/wiki/Behavior-driven_development
[3]:https://www.techopedia.com/definition/7035/end-to-end-test
[4]:http://www.protractortest.org
[5]:https://pt.wikipedia.org/wiki/TypeScript
[6]:https://daringfireball.net/projects/markdown/syntax
[7]:https://docs.gauge.org/plugins.html#language-reporting-plugins
[8]:https://docs.gauge.org/longstart.html#why-gauge