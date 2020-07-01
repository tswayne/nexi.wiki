Web requests are routed through routes.js to a controller action.  Nexi provides a simple interface do define controllers and actions that can be easily referenced in the routes file.  

### Location & file name
Controllers should reside in the `src/app/controllers/` directory, or any subdirectory within it.  A controller's filename must kebab case (my-file-name.js) ending in `-controller.js`.  Example: `home-page-controller.js`

### Structure
A controller is a class that inherits from nexi's BaseController.  Any public function can be referenced as a controller action by a route.  The file must export the controller class as the default export.

```
// src/app/controllers/home-page-controller.js
const { BaseController } = require('nexi')

class HomePageController extends BaseController {

  async welcome(req, res) {
    const user = this.context.models.users.findOne({ id: req.params.id })
    return res.render('home/welcome',  { user } )
  }
}
module.exports = HomePageController
```

By inheriting from BaseController, your controller has access to the application [context](https://github.com/tswayne/nexi/wiki/Context-&-Decorators), and eventually some helpful control flow functions.

### Requests & request params
All controller actions will be passed an instance of the [express request](https://expressjs.com/en/api.html#req) object.  You can use this object to access any inbound request data such as url params (`req.params`), query string parameters (`req.query`), json/form request bodies (`req.body`), etc.

### Responses
By default nexi applications are packaged with a templating engine, so nexi controllers are able to render a view using [express-handlebar's](https://github.com/express-handlebars/express-handlebars#renderfilepath-context-options) render method.  

Along with views, your controller can call and return any [express response](https://expressjs.com/en/api.html#res) method to return the correct response/response type.
