## Overview

The project is split into two repositories `backend` and `frontend`. The `frontend` serves to be the visualisation of the airbnb data in filtered form or as a heat map and provide an interface to get price predictions.

Thanks to flutter the frontend supports web-application, iOS and Android.

# Accessing the backend API
The API url that accesses the backend can be changed in the `host.dart` file. 
`http://localhost:5000` is stored by default, because this is also predefined in the docker file. 