# Authentication

> __IsAuthenticated__ to check he is auth before serving details using this helps attach req.user thereby we prevent details leak os a auth user getting anybody's dets.

> __HasRole__  to check role alone as core or admin or normie, if  wanted the role is admin then a higher role is also allowed in .(this can be changed to allow only that by changing the if condition from >= to == ).

> __HasPower__ only used for the endpoints /api/events/ to know if the user is a core or has the privilege for that particular event.

