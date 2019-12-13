[Server](https://github.com/chaolunner/ServerFramework/wiki)
---

Client
---

- Network Object

  Every network object needs to add a **NetworkIdentityComponent** and must be created using **NetworkPrefabFactory.Instantiate()**.
  
  [[https://github.com/chaolunner/FateForSpeed/wiki/images/network_identity_component.png]]

  - **UserId** is bound to the **id** of the server **user** table.

    [[https://github.com/chaolunner/FateForSpeed/wiki/images/server_user_id.png]]

  - **InstanceId** when created by a, it will be automatically incremented in order to prevent duplicates.

- Network Player

  In addition to adding **NetworkIdentityComponent**, each network player also needs to add **NetworkPlayerComponent**.

  [[https://github.com/chaolunner/FateForSpeed/wiki/images/network_player_component.png]]