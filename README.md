appId - bundle
deviceID - adjustID
adId - idfv
pushToken - firebase pushToken
oneLink - adjust deeplink
naming - attribution-данные от Adjust в JSON-формате
userAgent - юзер агент вебвью

func sendPostRequest() {
    guard let url = URL(string: "https://Example/") else { return }
    
    let payload = AnalyticsData(
        appId: "bundle",
        deviceID: "adjustID",
        adId: "idfv",
        pushToken: "firebase pushToken",
        oneLink: "adjust deeplink velue",
        naming: ["campaign": "summer_sale", "adgroup": "video_ads"], // attribution-данные от Adjust в JSON-формате
        userAgent: "WebView UserAgent"
    )
    
 
    var request = URLRequest(url: url)
    request.httpMethod = "POST"
    request.setValue("application/json", forHTTPHeaderField: "Content-Type")
    
    do {
        let jsonData = try JSONEncoder().encode(payload)
        request.httpBody = jsonData
    } catch {
        print("Ошибка кодирования JSON: \(error)")
        return
    }
    
    let task = URLSession.shared.dataTask(with: request) { data, response, error in
        if let error = error {
            print("Ошибка сети: \(error.localizedDescription)")
            return
        }
        
        if let httpResponse = response as? HTTPURLResponse {
            print("Статус код сервера: \(httpResponse.statusCode)")
        }
        
        if let data = data, let responseString = String(data: data, encoding: .utf8) {
            print("Ответ сервера: \(responseString)")
        }
    }
    
    task.resume()
}
