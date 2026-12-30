---
title: "Consommer un API avec SwiftUI"
---

# Consommer un API avec SwiftUI

Les objets connectés sont très souvent contrôlables via une application mobile.

En fait, l'application parlera généralement avec le serveur qui se chargera de communiquer avec l'objet connecté.

Vous vous en doutez, tout se fera via un API.

Je vous présente ici un exemple de code SwiftUI qui permet d'effectuer un appel d'API. Dans cet exemple, le code retrouve les informations à partir d'un API qui retourne l'URL d'images de chiens.

Les données JSON retournées par l'API seront décodées et stockées dans la structure ReponseApi.

**Fichier Models/ReponseApi.swift**

```
/// Pour recevoir les informations en provenance de l'API Dog Api : https://dog.ceo/api/breeds/image/random (aucune clé requise)
struct ReponseApi: Codable {
  var message: String
  var status: String
  var code: Int?
}
```

Et voici le code pour réaliser l'appel asynchrone vers l'API.

**SwiftUI**

```
import SwiftUI

struct ContentView: View {
  @State private var reponseApi: ReponseApi? = nil
  @State private var messageErreur = ""
  @State private var appelApiFait = false // permettra d'afficher une image de chargement en cours

  var body: some View {
    NavigationView {
      VStack {

        Spacer()

        if !appelApiFait {
          ProgressView()
        }
        else {
          if messageErreur == "" {
            AsyncImage(
              url: URL(string: reponseApi != nil ? reponseApi!.message : ""),
              content: { image in
                image.resizable()
                .aspectRatio(contentMode: .fit)
              },
              placeholder: {
                ProgressView()
            }
          )
        }
        else {
          Text(messageErreur)
        }
      }

      Spacer()

      Button(action: {
        Task {
          do {
            try await appelerApi()
          } catch {
            messageErreur = error.localizedDescription
          }
        }
      }) {
        Text("Nouvelle image")
          .padding()
          .foregroundColor(Color.white)
          .background(Color.gray)
          .cornerRadius(15.0)
        }
      } // fin VStack
    } // fin NavigationView
    .navigationTitle("Les pitous")
    .task {
      // Image chargée au départ
      do {
        try await appelerApi()
      } catch {
        messageErreur = error.localizedDescription
      }
    }
  }

  func appelerApi() async throws {
    appelApiFait = true
    let chaineURL = "https://dog.ceo/api/breeds/image/random"

    guard let url = URL(string: chaineURL) else {
      // Arrivera ici si l'URL est invalide, par exemple s'il s'agit d'une chaîne vide ou qui contient des caractères accentués.
      messageErreur = "Un problème empêche de retrouver l'image (code 1)."
      print("URL invalide : \\(chaineURL)")
      return
    }

    do {
      // lance la requête HTTP
      let (data, response) = try await URLSession.shared.data(from: url)

      // retrouve le code d'état HTTP  
      if let etatHTTP = (response as? HTTPURLResponse)?.statusCode {  

        switch etatHTTP {  
          case 200 :  
            // décode la réponse JSON  
            if let reponseDecodee = try? JSONDecoder().decode(ReponseApi.self, from: data) {  
              reponseApi = reponseDecodee  
            }  
            else {  
              // Arrivera ici si la réponse JSON ne correspond pas à la structure ReponseApi.  
              messageErreur = "Un problème empêche de retrouver l'image (code 2)."  
              print("Chaîne JSON non compatible : \\(String(data: data, encoding: .utf8) ?? "La chaîne est nil.")")  
            }  
            case 500 :  
              messageErreur = "Un problème empêche de retrouver l'image (code 3)."  
              print("Code d'erreur 500")  
            default :  
              messageErreur = "Un problème empêche de retrouver l'image (code 4)."  
              print("Code d'état HTTP : \\(etatHTTP)")  
            }  
          }  
          else {  
            // Arrivera ici si la réponse ne peut pas être transtypée vers HTTPURLResponse. En principe, ceci ne devrait jamais arriver.  
            messageErreur = "Un problème empêche de retrouver l'image (code 5)."  
            print("Mauvaise réponse : ", response)  
          }  
        }  
        catch {  
          // Arrivera ici si la requête HTTP a échoué, par exemple s'il n'y a plus d'internet ou si le serveur ne répond pas.  
          messageErreur = "Un problème empêche de retrouver l'image (code 6)."  
          print("Erreur : ", error)  
        }  
    }  
}
```

Dans le cas où l'application doit effectuer une requête de type POST, il faudra créer un objet de type URLRequest plutôt que de travailler seulement avec l'objet URL.

**SwiftUI**

```

...  
// configure la requête HTTP  
var request = URLRequest(url: url)  
request.setValue("application/json", forHTTPHeaderField: "Content-Type")  
request.setValue("application/json", forHTTPHeaderField: "Accept")  
request.httpMethod ="POST"  
request.httpBody = jsonData  

// lance la requête HTTP  
let (data, response) = try await URLSession.shared.data(for: request)  
...
```