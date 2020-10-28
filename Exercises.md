# Workshop 1
[Quiz](https://forms.gle/DvMGkuM22SCtwWQE9)


***


# Workshop 2

The List and Dropdown example from the last session:

`it('list and dropdown', () => {`
       `cy.visit('/')`
 
       `// 1. find list item by tag name`
       `cy.get('nav nb-select').click()`
       `cy.get('nb-option')`
           `.eq(1)`
           `.click()`
       `cy.get('nb-layout-header nav')`
           `.should('have.css', 'background-color', 'rgb(34, 43, 69)')`
 
       `// 2. find list item by text`
       `cy.get('nav nb-select').click()`
       `cy.get('.option-list')`
           `.contains('Dark')`
           `.click()`
   `})`


Write test for next scenario. We want to:
1. verify that each of list item is possible to select
1. verify that text inside the menu box is changed for each selected list item
1. verify the color is changed for each selected item
1. verify that menu is collapsed after we select the last item

Tips (not necessary to have):
* try to write a test without repeating the code
* try to work with objects and variables
* try to use -for each- loop

Warning:
* each list item value has space in the beginning of the string


