<table>
<tr>
    <td>Stack</td>
    <td>Java / Spring</td>
</tr>
<tr>
    <td>Deployment</td>
    <td>Fly.io</td>
</tr>
<tr>
    <td>Base URL</td>
    <td>https://shy-bye-app.fly.dev</td>
</tr>
</table>

<details>
  <summary>
    <h2>GET <code>/login</code></h2>
    <p>Login as a user with the provided credentials</p>
  </summary>

  Request Schema
  ```json
  {
    "username": "string",
    "password": "string"
  }
  ```

  Response Schema
  ```json
  {
    "userId": 0,
    "username": "string",
    "password": "",
    "userPoints": 0
  }
  ```
</details>

<details>
  <summary>
    <h2>GET <code>/users</code></h2>
    <p>Request a list of all users</p>
  </summary>

  Response Schema
  ```json
  [
    {
      "userId": 0,
      "username": "string",
      "password": "",
      "userPoints": 0
    }
  ]
  ```
</details>

<details>
  <summary>
    <h2>POST <code>/users</code></h2>
    <p>Create a new user with the provided credentials</p>
  </summary>

  Request Schema
  ```json
  {
    "username": "string",
    "password": "string"
  }
  ```
</details>

<details>
  <summary>
    <h2>GET <code>/users/[int:userId]</code></h2>
    <p>Request a single user by their ID</p>
  </summary>

  Response Schema
  ```json
  {
    "userId": 0,
    "username": "string",
    "password": "",
    "userPoints": 0
  }
  ```
</details>

<details>
  <summary>
    <h2>GET <code>/users/[int:userId]/challenges</code></h2>
    <p>Request a list of all user-completed challenges by user ID</p>
  </summary>

  Response Schema
  ```json
  [
    {
      "id": 0,
      "userId": 0,
      "challengeId": 0
    }
  ]
  ```
</details>

<details>
  <summary>
    <h2>POST <code>/users/[int:userId]/challenges/[int:challengeId]</code></h2>
    <p>Complete a challenge as a user by their respective IDs</p>
  </summary>

  Response Schema
  ```json
  {
    "userId": 0,
    "username": "string",
    "password": "",
    "userPoints": 0
  }
  ```
</details>

<details>
  <summary>
    <h2>GET <code>/challenges</code></h2>
    <p>Request a list of all challenges</p>
  </summary>

  Response Schema
  ```json
  [
    {
      "challengeId": 0,
      "challengeName": "string",
      "challengeDescription": "string",
      "challengePoints": 0,
      "difficulty": "string",
      "rewardId": 0
    }
  ]
  ```
</details>

<details>
  <summary>
    <h2>GET <code>/rewards</code></h2>
    <p>Request a list of all rewards</p>
  </summary>

  Response Schema
  ```json
  [
    {
      "rewardId": 0,
      "rewardName": "string",
      "rewardDescription": "string",
      "rewardImage": null
    }
  ]
  ```
</details>