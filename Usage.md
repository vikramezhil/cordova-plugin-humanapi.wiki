<b>Cordova, Ionic 1</b>

    window.plugin.humanapi.trigger("init", "CLIENT_ID", "CLIENT_SECRET", "USER_ID", "PUBLIC_TOKEN", "ACCESS_TOKEN", function(result) {
        alert("Result = " + JSON.stringify(result))
    }, function(error) {
        alert("Error = " + JSON.stringify(error))
    })

<b>Ionic 2+</b>

    var humanAPI: any = window
    humanAPI.plugin.humanapi.trigger("init", "CLIENT_ID", "CLIENT_SECRET", "USER_ID", "PUBLIC_TOKEN", "ACCESS_TOKEN", (result) => {
      alert("Result = " + JSON.stringify(result))
    }, (error) => {
      alert("Error = " + JSON.stringify(error))
    })