## Testing Approach

The project will use a TDD (Test Driven Development) approach. I.e. a test is first written. Then code to make the test pass is written.

## Unit Tests

Using a component centric file structure, each component will have a test file. The structure of this file will be as follows:


    describe('Component', () => {
     beforeEach(() => {
     //Do something
     })
     it('renders', () => {
      //Test
     })
    })


### Typical Unit Tests

The following is a list of example Unit tests to create:
* Component render test
* Test to verify number of components that are rendered
* Test to confirm all component props can be instantiated (state or function)
* Test component associated functions

### Snapshot Testing

Snapshot tests are a very useful tool whenever you want to make sure your UI does not change unexpectedly.

A typical snapshot test case for a app renders a UI component, takes a snapshot, then compares it to a reference snapshot file stored alongside the test. The test will fail if the two snapshots do not match: either the change is unexpected, or the reference snapshot needs to be updated to the new version of the UI component.

    () => expect(wrapper).toMatchSnapshot()
This will output a snapshot file that contains a 'render' of what your Component looks like. This must be correct in order to write tests for your component. 

## Browser Tests

This will be performed using Selenium 