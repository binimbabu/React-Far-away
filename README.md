Select in react

 <select>
        {Array.from({ length: 20 }, (_, i) => i + 1).map((num) => (
          <option value={num} key={num}>
            {num}
          </option>
        ))}
      </select>

select takes array from where first argument is length 20 then second argument is map function. Inside the map function (in Array.from)  first argument is current value (i.e here _ ) , second argument is the index. Second map (outside of Array.from) has option and 'num' as value.




Form in react


function Form() {
  function handleSubmit(event) {
    event.preventDefault(); //prevents reloading of the page
  }
  return (
    <form className="add-form" onSubmit={handleSubmit}>
      <h3>What do you need for your trip</h3>
      <select>
        {Array.from({ length: 20 }, (_, i) => i + 1).map((num) => (
          <option value={num} key={num}>
            {num}
          </option>
        ))}
      </select>
      <input type="text" placeholder="Item .." />
      <button>Add</button>
    </form>
  );
}

form listens to event (i.e by handleSubmit onSubmit function event) when we add value to 'input' field or when button 'Add' is clicked.

To get form elements (i.e here select value, input value we use controlled elements)

Controlled elements 

 By default, input fields such as input and select maintain their own state inside the DOM, specifically within the HTML element itself. This makes it difficult to read their values and leaves the state in the DOM, which is not ideal for many reasons. In React, we prefer to keep all state in a central place, inside the React application, not in the DOM.

To achieve centralized state management, we use a technique called controlled elements. With this technique, React controls and owns the state of input fields, not the DOM. To implement controlled elements, we follow three steps:

Create a piece of state.
Use that state as the value of the input field.
Update the state when the input changes.

example

const [description, setDescription] = useState("");
 <input
        type="text"
        placeholder="Item .."
        value={description}
        onChange={(event) => setDescription(event.target.value)}
      />


value of input field is ( value={description} ) and onChange event value is set i setDescription state with event.target.value.So whatever we type in form input field will come in the 'description' state by firing onChange event in setDescription (which sets the 'description' state). So we need both the 'value' and 'onChange' in input field.

In select

<select
        value={quantity}
        onChange={(event) => setQuantity(event.target.value)}
      >
        {Array.from({ length: 20 }, (_, i) => i + 1).map((num) => (
          <option value={num} key={num}>
            {num}
          </option>
        ))}
      </select>


In select value={num} will pass value to event.target.value inside setQuantity(event.target.value) , value={num} gets the value but to be update with the new selection of select value change we need to use setQuantity in onChange event.
Since 'event.target.value' is returning string we can convert to number using 'Number(event.target.value)'.

Controlled elements steps done the following way

Create a piece of state. (eg const [description, setDescription] = useState("");
)
Use that state as the value of the input field. ( eg  value={description} )
Update the state when the input changes. (eg  onChange={(event) => setDescription(event.target.value) )


After this in the 'handleSubmit' function of onSubmit

function handleSubmit(event) {
    event.preventDefault();
    if (!description) return; //prevents reloading of the page
    const newItem = { description, quantity, packed: false, id: Date.now() };
    console.log(newItem);
    setDescription("");
    setQuantity(1);
  }

newItem will get value after we enter the description and quantity in the form

If description not added in the form then the form values should not return anything, for that we give below piece of code

  if (!description) return;

After the form is to submitted we need to clear the form for that we use the code below

  setDescription("");
    setQuantity(1); 

Example

function App() {
  return (
    <div className="app">
      <Logo />
      <Form />
      <PackingList />
      <Stats />
    </div>
  );
}

function Form() {
  const [description, setDescription] = useState("");
  const [quantity, setQuantity] = useState(1);
  function handleSubmit(event) {
    event.preventDefault();
    if (!description) return; //prevents reloading of the page
    const newItem = { description, quantity, packed: false, id: Date.now() };
    console.log(newItem);
    setDescription("");
    setQuantity(1);
  }
  return (
    <form className="add-form" onSubmit={handleSubmit}>
      <h3>What do you need for your trip</h3>
      <select
        value={quantity}
        onChange={(event) => setQuantity(Number(event.target.value))}
      >
        {Array.from({ length: 20 }, (_, i) => i + 1).map((num) => (
          <option value={num} key={num}>
            {num}
          </option>
        ))}
      </select>
      <input
        type="text"
        placeholder="Item .."
        value={description}
        onChange={(event) => setDescription(event.target.value)}
      />
      <button>Add</button>
    </form>
  );
}

function PackingList() {
  return (
    <div className="list">
      <ul>
        {initialItems.map((item) => (
          <Item item={item} key={item.id} />
        ))}
      </ul>
    </div>
  );
}


To pass 'Form' function data to 'PackingList' function we cannot use props. Where 'Form' and 'PackingList' are siblings. props can transfer down the tree from parent to child not child to parent or between siblings.


State vs Props

State is an internal data which is owned by component because state is created inside component. State can be updated by the component itself.
Updating state causes component to re-render.

Props are external data owned by parent component. Props are communication channel between parent and child components where parent component can pass data to child component. Props are read only so that cannot be modified by the receiving component.

Let's analyze this in a code example. One of the props passed to the Question component is called "upVotes". That upVotes variable is actually state in the parent component. It is created using the useState Hook, and therefore upVotes is in fact state.
If this piece of state is updated, of course the Question component, which owns the state, will be re-rendered. But it makes sense that the child component, which receives that state as props, should also be re-rendered.







State Management

State management used in cases where one way data flow, child to parent communication, accessing global state, when to use state, types of state local vs global, where to place each piece of state.

Fundamentals of State Management

State management - Deciding when to create pieces of state, what types of stat are necessary, where to place each piece of state and how data flows through the app. State are of 2 types local and global state.
Local state are state needed only by one or few components mostly child components and sibling components. State that is defined in a component and only that component and child components have access to it (by passing via props). Example search text field where only text field is aware of what data is typed into it. Always start with local state intms of usage and move to global state when required.
Global state - State that many different components requires access to. When we define a state global then that state is accessible to every component in the entire application (global state shared between all the components, so we can also call this global state as shared state). We can define global state using Context API and external global state Redux. For example in an e-commerce website shopping cart is a global state. Because shopping cart is shared in each product in e-commerce state.

When to create State and Where to place State facts analyzes can be done as follows
1. Need to store data
2. Will data change at some point
  2.1  Will data change at some point-> No 
  if data doesn't change at some point then we use regular 'const' variable
  2.2  Will data change at some point-> Yes 
   If data changes at some point or in future then is it possible to compute or calculate new data from existing piece of state or props then we should derive state
   2.2.1 If updating the state using existing props and state, 
   should it re-render component -> No
       2.2.1.1 using 'useRef' will persist the data over time like regular state but doesn't re-render the component.
   2.2.2 If updating the state using existing props and state, 
   should it re-render component -> Yes 
       2.2.2.1 create a new state using 'useState' in the component and place the new state created into the component where you are building. 
       2.2.2.1.1 where to place the state in the component
            2.2.2.1.1.1 If state is to be used by the same component where we created state -> Yes
             2.2.2.1.1.1.1 Leave in the same component.
           2.2.2.1.1.2 If state is to be required by the child component where we created state in parent component  -> Yes
             2.2.2.1.1.2.1 Pass to child via props.
           2.2.2.1.1.3 If state is to be required by the parent component or sibling component where we created state in child component  -> Yes
             2.2.2.1.1.3.1 Lift state up to first common parent component. ( this is called in React as lifting state up)
           2.2.2.1.1.4 If state is to be required by the sibling components (require all along the component tree)  -> Yes 
            2.2.2.1.1..4.1 Then we use global state
 






Thinking About State and Lifting State Up



const newItem = { description, quantity, packed: false, id: Date.now() };
handleAddItems(newItem);

 We need to add item 'newItem' to the 'PackingList'. So we need to create new state with empty array (since the items in the packing list is empty initially)

 const [items, setItems] = useState([]);


function handleAddItems(item){
    setItems((items)=>[...items, item])
  }

Here 'items' is the current array of existing items and 'item' is the new item to added. We cannot use 'push' instead state is immutable.




  function Form() {
  const [description, setDescription] = useState("");
  const [quantity, setQuantity] = useState(1);
  const [items, setItems] = useState([]);
  function handleAddItems(item) {
    setItems((items) => [...items, item]);
  }
  function handleSubmit(event) {
    event.preventDefault();
    if (!description) return; //prevents reloading of the page
    const newItem = { description, quantity, packed: false, id: Date.now() };
    handleAddItems(newItem);
    console.log(newItem);
    setDescription("");
    setQuantity(1);
  }
  return (
    <form className="add-form" onSubmit={handleSubmit}>
      <h3>What do you need for your trip</h3>
      <select
        value={quantity}
        onChange={(event) => setQuantity(Number(event.target.value))}
      >
        {Array.from({ length: 20 }, (_, i) => i + 1).map((num) => (
          <option value={num} key={num}>
            {num}
          </option>
        ))}
      </select>
      <input
        type="text"
        placeholder="Item .."
        value={description}
        onChange={(event) => setDescription(event.target.value)}
      />
      <button>Add</button>
    </form>
  );
}

function PackingList() {
  return (
    <div className="list">
      <ul>
        {initialItems.map((item) => (
          <Item item={item} key={item.id} />
        ))}
      </ul>
    </div>
  );
}


function App() {
  return (
    <div className="app">
      <Logo />
      <Form />
      <PackingList />
      <Stats />
    </div>
  );
}



We need to pass 'items' state ( const [items, setItems] = useState([]);) from 'Form' component to 'PackingList' component. We cannot pass the data from 'Form' component to 'PackingList' component using Props because 'Form' component is a sibling component to 'PackingList' not a parent component. Solution to this passing state between sibling is lifting state up. That is taking the state ( const [items, setItems] = useState([]);) and move the state to closest parent component (which is the App component ). App component is the parent to both 'Form' Component and "PackingList' component. And also 'handleAddItems' to be moved to App component.

example

function App() {
  const [items, setItems] = useState([]);
  function handleAddItems(item) {
    setItems((items) => [...items, item]);
  }
  return (
    <div className="app">
      <Logo />
      <Form onAddItems={handleAddItems} />
      <PackingList items={items} />
      <Stats />
    </div>
  );
}

Accept 'onAddItems' as props in 'Form' component and call 'onAddItems' in 'Form' component and passing 'newItem' in this method of 'onAddItems' argument. (  onAddItems(newItem); ). 'handleAddItems' assist in adding the items of the form and updates the state, So, we pass 'onAddItems' as Props to 'Form' component and (onAddItems(newItem);) in 'Form' component
will update the state'items' in 'App' component thats the immediate parent component. Hence when the updated state is passed as Props to 'PackingList' component.

function Form({ onAddItems }) {
  const [description, setDescription] = useState("");
  const [quantity, setQuantity] = useState(1);

  function handleSubmit(event) {
    event.preventDefault();
    if (!description) return; //prevents reloading of the page
    const newItem = { description, quantity, packed: false, id: Date.now() };
    onAddItems(newItem);
    console.log(newItem);
    setDescription("");
    setQuantity(1);
  }
  return (
    <form className="add-form" onSubmit={handleSubmit}>
      <h3>What do you need for your trip</h3>
      <select
        value={quantity}
        onChange={(event) => setQuantity(Number(event.target.value))}
      >
        {Array.from({ length: 20 }, (_, i) => i + 1).map((num) => (
          <option value={num} key={num}>
            {num}
          </option>
        ))}
      </select>
      <input
        type="text"
        placeholder="Item .."
        value={description}
        onChange={(event) => setDescription(event.target.value)}
      />
      <button>Add</button>
    </form>
  );
}


Lifting State Up means when we want to share multiple states between sibling components then we move state and setState to immediate common parent component.




Child to parent communication

Deleting item where the 'close' symbol is in 'Item' component, but the state is in 'App' component.

 function handleDeleteItems(id) {
    setItems((items) => items.filter((item) => item.id !== id));
  }




'handleDeleteItems' function in App component. Pass 'handleDeleteItems ' as Props to 'PackingList' in App component.


function App() {
  const [items, setItems] = useState([]);
  function handleAddItems(item) {
    setItems((items) => [...items, item]);
  }
  function handleDeleteItems(id) {
    setItems((items) => items.filter((item) => item.id !== id));
  }
  return (
    <div className="app">
      <Logo />
      <Form onAddItems={handleAddItems} />
      <PackingList items={items} onDeleteItems={handleDeleteItems} />
      <Stats />
    </div>
  );
}



   ' <PackingList items={items} onDeleteItems={handleDeleteItems} />'

Now 'handleDeleteItems' as has been passed as 'onDeleteItems' into 'PackingList' component. 'onDeleteItems' should be passed as props from 'PackingList' component to 'Item' component.

 function PackingList({ items, onDeleteItems }) {
  return (
    <div className="list">
      <ul>
        {items.map((item) => (
          <Item item={item} key={item.id} onDeleteItems={onDeleteItems} />
        ))}
      </ul>
    </div>
  );
}


we have to pass 'id' in the 'onDeleteItems', so we need to pass as a callback function in onClick event in 'Close' button (like  <button onClick={() => onDeleteItems(item.id)}>❌</button> ). Here, 'onDeleteItems' will be called only if the button is clicked.

function Item({ item, onDeleteItems }) {
  return (
    <li>
      <span style={item.packed ? { textDecoration: "line-through" } : {}}>
        {item.quantity} &nbsp;
        {item.description}
        <button onClick={() => onDeleteItems(item.id)}>❌</button>
      </span>
    </li>
  );
}


to add checkbox we add checkbox in 'Item' component

function Item({ item, onDeleteItems }) {
  return (
    <li>
      <input type="checkbox" />
      <span style={item.packed ? { textDecoration: "line-through" } : {}}>
        {item.quantity} &nbsp;
        {item.description}
        <button onClick={() => onDeleteItems(item.id)}>❌</button>
      </span>
    </li>
  );
}


Add 'toggleItem' function which will get the id where checkbox is checked and toggle the packed property when the checkbox is checked and unchecked in 'App' component. like below

function toggleItem(id) {
    setItems((items) =>
      items.map((item) =>
        item.id === id ? { ...item, packed: !item.packed } : item
      )
    );
  }


And we pass 'toggleItem' function as props to 'PackingList' component like below

 <PackingList
        items={items}
        onDeleteItems={handleDeleteItems}
        onToggleItem={toggleItem}
      />

example of App:-

function App() {
  const [items, setItems] = useState([]);
  function handleAddItems(item) {
    setItems((items) => [...items, item]);
  }
  function handleDeleteItems(id) {
    setItems((items) => items.filter((item) => item.id !== id));
  }
  function toggleItem(id) {
    setItems((items) =>
      items.map((item) =>
        item.id === id ? { ...item, packed: !item.packed } : item
      )
    );
  }
  return (
    <div className="app">
      <Logo />
      <Form onAddItems={handleAddItems} />
      <PackingList items={items} onDeleteItems={handleDeleteItems} />
      <Stats />
    </div>
  );
}

The we pass onToggleItem as Props from 'PackingItem' component to 'Item' component (like  <Item item={item} key={item.id onDeleteItems={onDeleteItems} onToggleItem={onToggleItem} /> )


function PackingList({ items, onDeleteItems, onToggleItem }) {
  return (
    <div className="list">
      <ul>
        {items.map((item) => (
          <Item
            item={item}
            key={item.id}
            onDeleteItems={onDeleteItems}
            onToggleItem={onToggleItem}
          />
        ))}
      </ul>
    </div>
  );
}

In 'Item' component we will onChange event for checkobx input we will pass the id as a function return statement with id to the 'onToggleItem'
(i.e   <input type="checkbox" onChange={() => onToggleItem(item.id)} /> )

example

function Item({ item, onDeleteItems, onToggleItem }) {
  return (
    <li>
      <input type="checkbox" onChange={() => onToggleItem(item.id)} />
      <span style={item.packed ? { textDecoration: "line-through" } : {}}>
        {item.quantity} &nbsp;
        {item.description}
        <button onClick={() => onDeleteItems(item.id)}>❌</button>
      </span>
    </li>
  );
}




Derived State

State that is computed from an existing piece of state or from props is called derived state.

For example:

const [cart, setCart] = useState([
{name: "JavaScript", price:15.99},
{name: "Java", price : 20.00}
])

const [numItems, setNumItems] = useState(2);
const [totalPrice, SetTotalPrice] = useState(35.99);

In the below example 'cart' should have only 2 items each time when item is added or deleted, since 'numItems' state is set as 2. Similarly 'cart' should have only totalPrice set as 35.99 each time when item is added or deleted.
Here cart, numItems, totalPrice are 3 separate pieces of state even though numItems, totalPrice depend on cart.
Need to keep them all in sync (update together)
3 state updates will cause 3 re-renders .

Instead of above example we can re-write as follows

const [cart, setCart] = useState([
{name: "JavaScript", price:15.99},
{name: "Java", price : 20.00}
])

const numItems = cart.length;
const totalPrice = cart.reduce((acc, cur) => acc + cur.price, 0);


Here numItems, totalPrice can be regular variables instead of using useState each. These numItems, totalPrice are examples of derived state. 
most of the time, we cannot derive state, but whenever you have a situation like this one, where one state can easily be computed from another, always prefer derived state.

Do not create two state variables if you actually only need one. This is a very common beginner mistake, but now you will be able to avoid it.


numItems is an example of derived state as by the 'items.length' can calculate the length of items.

 const [items, setItems] = useState([]);
  const numItems = items.length;


example of App component

function App() {
  const [items, setItems] = useState([]);
  function handleAddItems(item) {
    setItems((items) => [...items, item]);
  }
  function handleDeleteItems(id) {
    setItems((items) => items.filter((item) => item.id !== id));
  }
  function toggleItem(id) {
    setItems((items) =>
      items.map((item) =>
        item.id === id ? { ...item, packed: !item.packed } : item
      )
    );
  }
  return (
    <div className="app">
      <Logo />
      <Form onAddItems={handleAddItems} />
      <PackingList
        items={items}
        onDeleteItems={handleDeleteItems}
        onToggleItem={toggleItem}
      />
      <Stats items={items} />
    </div>
  );
}

Example of Stats component
function Stats({ items }) {
  if (!items.length) // if no items then display the following paragraph
    return (
      <p className="stats">
        <em>Start adding some items to your packing list</em>
      </p>
    );
//if items exists then the following lines are executed
  const numItems = items.length; 
  const numPacked = items.filter((item) => item.packed).length;
  const percentPacked = Math.round((numPacked / numItems) * 100);
  return (
    <footer className="stats">
      <em>
        {percentPacked === 100
          ? "You got everything ready to go"
          : `You have ${numItems} items on your list, and you already  packed ${numPacked} (${percentPacked}%)`}
      </em>
    </footer>
  );
}




Sorting Items

Add the following code in 'PackagingList' component

 <div className="actions">
        <select value={sortBy} onChange={(event) => setSortBy(event.target.value)}>
          <option value="input">Sort by input order</option>
          <option value="description">Sort by description</option>
          <option value="packed">Sort by packed status</option>
        </select>
      </div>

Then add 'sortBy' state in 'PackagingList' component (i.e 

  const [sortBy, setSortBy] = useState("input"); )

here 'sortBy' state is initiallized to "input" which is the first option in 'select' which we wrote. Sorting base on input order, description and packed state code is as follows

let sortedItem;
  if (sortBy === "input") sortedItem = items;
  if (sortBy === "description") {
    sortedItem = items
      .slice()
      .sort((a, b) => a.description.localeCompare(b.description));
  }
  if (sortBy === "packed") {
    sortedItem = items
      .slice()
      .sort((a, b) => Number(a.packed) - Number(b.packed));
  }



Full example of PackingList component

function PackingList({ items, onDeleteItems, onToggleItem }) {
  const [sortBy, setSortBy] = useState("input");
  let sortedItem;
  if (sortBy === "input") sortedItem = items;
  if (sortBy === "description") {
    sortedItem = items
      .slice()
      .sort((a, b) => a.description.localeCompare(b.description));
  }
  if (sortBy === "packed") {
    sortedItem = items
      .slice()
      .sort((a, b) => Number(a.packed) - Number(b.packed));
  }
  return (
    <div className="list">
      <ul>
        {sortedItem.map((item) => (
          <Item
            item={item}
            key={item.id}
            onDeleteItems={onDeleteItems}
            onToggleItem={onToggleItem}
          />
        ))}
      </ul>
      <div className="actions">
        <select
          value={sortBy}
          onChange={(event) => setSortBy(event.target.value)}
        >
          <option value="input">Sort by input order</option>
          <option value="description">Sort by description</option>
          <option value="packed">Sort by packed status</option>
        </select>
      </div>
    </div>
  );
}


and 'sortedItem' is map in jsx of PackingList component



Clearing the list

the following line of code is clearing the items added in App component

 function handleReset() {
    const confirm = window.confirm("Are you sue you want to delete all items");
    if (confirm) setItems([]);
  }
