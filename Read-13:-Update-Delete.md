[Sending Form Data](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Sending_and_retrieving_form_data)

## Reference
### [HTML5 Forms Reference](https://htmlreference.io/forms/)
Pay special attention to the “action” and “method” attributes.
> The `<form>` element defines how the data will be sent. All of its attributes are designed to let you configure the request to be sent when a user hits a submit button. The two most important attributes are action and method.

### The `action `attribute
This attribute defines where the data gets sent. Its value must be a valid URL. If this attribute isn't provided, the data will be sent to the URL of the page containing the form.

In this example, the data is sent to an absolute URL — `http://example.com`:

`<form action="http://example.com">`
Here, we use a relative URL — the data is sent to a different URL on the server:

`<form action="/somewhere_else">`


[Video Series on Styling HTML5 Forms](https://www.youtube.com/playlist?list=PL4cUxeGkcC9g5_p_BVUGWykHfqx6bb7qK)Note that this video series is approximately 40 minutes long. You do not need to watch every video from the series but should keep it handy for reference as you style your book app during lab time.