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
