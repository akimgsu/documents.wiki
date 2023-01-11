## Basic
### install & start
* documentation: https://reactjs.org/docs/create-a-new-react-app.html
* npx create-react-app [name]
* Component base & JSX
```
const element = <h1>Hello, world!</h1>;
```
### CSS
* inline
```
<div>
  <h1 style={{ color: "#f00", borderRight: "2px solid #000"}}>test</h1>
</div>
```
* App.module.css: 

* index.css: grobal
### Event
```
export default function hello() {
    function showName() {
        console.log("Test");
    }
    function showAge(age) {
        console.log("Test", age);
    }
    function showText(e) {
        console.log("Test", e.target.value);
    }
    return (
        <div>
            <button onClick={showName}>Name</button>
            <button onClick={() => { showAge(30) }}>Age</button>
            <input type="text" onChange={showText} />
        </div>
    )
}
```
### state
* https://reactjs.org/docs/hooks-overview.html
```
export default function hello() {
    const [name, setName] = useState('Mike');
    function changeName() {
        const newName = name === 'Mike' ? 'James' : 'Mike';
        setName(newName);
    }
    return (
        <div>
            <button onClick={changeName}>Change</button>
        </div>
    )
}
```
### props
* Read only
### routing
* npm i react-router-dom
```
import { BrowserRouter, Route, Switch } from "react-router-dom"
function App() {
  return (
    <BrowserRouter>
      <div className="App">
        <Header />
        <Switch>
          <Route exact path="/">
            <DayList />
          </Route>
          <Route path="/day/:day">
            <Day />
          </Route>
          <Route>
            <EmptyPage />
          </Route>
        </Switch>
      </div>
    </BrowserRouter>
  );
}
export default App;
```
### Json server
* npm i -g json-server
* json-server --watch ./src/db/data.json --port 3002
### custom hook
```
import { useEffect, useState } from "react";
export default function useFetch(url) {
    const [data, setData] = useState([]);
    useEffect(() => {
        fetch(url)
            .then(res => {
                return res.json();
            })
            .then(data => {
                setData(data);
            });
    }, [url]);
    return data;
}
``` 