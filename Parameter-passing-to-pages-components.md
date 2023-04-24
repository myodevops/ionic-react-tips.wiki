There are various ways to pass parameters to a routed pages in Ionic React. Here are some of them.

### With a GET call in a ionic route page
First you have to set up the GET call with the parameters that you want to pass, as in the IonItem example:
```tsx
<IonItem button href="./mypage?myparam=something">
...
</IonItem>
```
In the routed page, defined in href property, you can estrapolate the list of the paraeter with the folow Javascript instruction:
```tsx
const searchParams = new URLSearchParams(document.location.search);
```
The element `searchParams` become an array with all the parameter of the GET as components.

### Using the parameter construct in React
The parameters are defined in the declaration of the Route like is:
```tsx
<Route exact path="/mypage/:param1/:param2" />
```
In the page `mypage` you must declare 