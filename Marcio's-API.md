# Marcio's API

[The API](https://bubble-machine-api-dummy.herokuapp.com/swagger-ui/index.html)

## Basic functions
Marcio the researcher here at the HvA asked us to write the frontend for his model. He made his own API with a socket connection for us to work with. The API has some basic functions, it starts off with creating a session by writing a `POST` request, then it is possible to make a `GET` request to see the data of the session. To increase the steps, you once again make a `POST` request increasing the steps and a `GET` request to receive the data. If you want to reset the current session, you make a `PUT` request. 

```javascript
const fetchDataFromAPI = async (method, url) => {
  if (method === 'PUT' || method === 'POST') {
    fetch(url, {
      method: `${method}`
    })
  } else {
    const response = await fetch(url, {
      method: `${method}`,
      mode: 'cors'
    })
    const data = response.json()
    return data
  }
}
```

Because of some errors, we need to specify the mode to CORS for a `GET` request. Which isn't necessary for the `POST` and `PUT` requests. 

## Next phase

The end goal is to have some parameters which would influence his model. However, these functions haven't been implemented in the API yet. 