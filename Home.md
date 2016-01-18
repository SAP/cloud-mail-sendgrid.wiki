# Using Sendgrid Email Service from HANA Cloud Platform

This wiki should be used as a starting point for implementing HCP applications (in Java) using Sengrid's email service capabilities. It exemplifies the basic usage of Sendgrid's APIs from an application deployed on HANA Cloud Platform (HCP). For advanced usage, please have an in-depth look at [Sendgrid's official documentation](https://sendgrid.com/docs/index.html).

The current guide describes 3 scenarios:
- [Sending emails via SMTP](#smtp_example)
- [Sending emails using Sendgrid's Web API](#http_example)
- [Sending emails using Sendgrid's Java library](#sendgrid_library_example)

## Preliminaries

In order to use the Sendgrid email service, one must first enable it via the Cloud Cockpit by accessing the Email module and performing the registration steps. This will result in getting a Sendgrid username and password.

Secondly, in order to use the Sendgrid Web API on HCP, one should define an [http destination](https://help.hana.ondemand.com/help/frameset.htm?60735ad11d8a488c83537cdcfb257135.html) at account or application level, depending on the use case, as it will be detailed in the sequel.

## <a name='smtp_example'></a>Sending emails via SMTP
The HCP platforms allows external SMTP calls through [mail destinations](https://help.hana.ondemand.com/help/frameset.htm?a191df7fa8f84be18578b3da3dd10654.html). For using Sendgrid, one should define a mail destination as follows (at application level):

    Type=MAIL
    Name=Sendgrid
    mail.description=Sendgrid SMTP destination
    mail.user=<<your Sendgrid user>>
    mail.password=<<your Sendgrid password>>
    mail.transport.protocol=smtp
    mail.smtp.host=smtp.sendgrid.net
    mail.smtp.port=587
    mail.smtp.auth=true
    mail.startttls.enable=true

You may copy and paste the previous destination description in a text file, replace the username and password values and import it either via the Cloud Cockpit, either via Eclipse.

Then, in your code, you will have to "read" the destination:

    @Resource(name = "mail/Sendgrid") 
    private Session mailSession;

Don't forget to import `javax.mail.Session` (and other `javax.mail` classes).

Now, for assembling an email message to be sent via SMTP, you may start from the following example method:

    public createMessage(String from, String to, String subject, String body) {
    	MimeMessage mimeMessage = new MimeMessage(mailSession);
    	try {
	    	InternetAddress[] fromAddress = InternetAddress.parse(from);
	        InternetAddress[] toAddresses = InternetAddress.parse(to);
	    	
	    	mimeMessage.setFrom(fromAddress[0]);
	        mimeMessage.setRecipients(RecipientType.TO, toAddresses);
	        mimeMessage.setSubject(subject, "UTF-8");
	        MimeMultipart multiPart = new MimeMultipart("alternative");
	        MimeBodyPart part = new MimeBodyPart();
	        part.setText(body, "utf-8", "plain");
	        multiPart.addBodyPart(part);
	        mimeMessage.setContent(multiPart);
    	} catch (Exception e) {
    		LOGGER.error("There was an error when initializing the mail message:");
    		LOGGER.error(e.getMessage());
    	}
        return mimeMessage;
    }

After the message has been assembled, it can be sent using the following method:

    public void send(MimeMessage mimeMessage) throws ServletException {
    	try {
	        transport = mailSession.getTransport();
	    	transport.connect();
	        transport.sendMessage(mimeMessage, mimeMessage.getAllRecipients());
    	} catch (Exception e) {
    		LOGGER.error("Sending mail with SMTP via Sendgrid API failed!", e);
            throw new ServletException(e);
    	} finally {
            // Close transport layer
            if (transport != null) {
                try {
                    transport.close();
                } catch (MessagingException e) {
                    throw new ServletException(e);
                }
            }
        }
    }

Now you may execute the code in the following manner (suppose you are doing it from a servlet), and make a GET call with parameters `from`, `to`, `subject`, `body`:

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String from = request.getParameter("from");
        String to = request.getParameter("to");
        String subjectText = request.getParameter("subject");
        String mailText = request.getParameter("body");
        MimeMessage message = createMessage(from, to, subjectText, mailText);
        send(message);
    }

## <a name='http_example'></a> Sending emails using Sendgrid's Web API
The HCP platforms allows external HTTP calls through [http destinations](https://help.hana.ondemand.com/help/frameset.htm?b068356dd7c34cf7ad6b6023deeb317d.html). For using [Sendgrid's Web API](https://sendgrid.com/docs/API_Reference/Web_API/index.html), one should define an http destination as follows (at account or application level):

    Name=SendgridAPI
    URL=https\://api.sendgrid.com/api/
    ProxyType=Internet
    Type=HTTP
    CloudConnectorVersion=2
    Authentication=NoAuthentication

Just as in the previous case, simply import the destination either via the Cloud Cockpit, either via Eclipse.
To make use of it, first insert the following lines in your web.xml file:

    <resource-ref>
      <res-ref-name>connectivity/DestinationFactory</res-ref-name>
      <res-type>com.sap.core.connectivity.api.DestinationFactory</res-type>
    </resource-ref>

Then, in your code, initialize the destination:

    Context ctx = new InitialContext();
    DestinationFactory destinationFactory = (DestinationFactory)ctx.lookup(DestinationFactory.JNDI_NAME);
    sendgridDestination = (HttpDestination) destinationFactory.getDestination("SendgridAPI");

For more information about the use of http destinations, please refer to the examples and instructions given [here](https://help.hana.ondemand.com/help/frameset.htm?e592cf6cbb57101495d3c28507d20f1b.html).

Next, we're going to make a POST call to the endpoint URL responsible for sending emails (https://api.sendgrid.com/api/mail.send.json or https://api.sendgrid.com/api/mail.send.xml - depending on the desired response format), as specified on Sendgrid's [API reference page](https://sendgrid.com/docs/API_Reference/Web_API/mail.html). This call has some mandatory parameters, but basically the POST data should look something like below:

    api_user=<<your_sendgrid_username>>&<<api_key=your_sendgrid_password>>&to[]=destination@example.com&
    toname[]=Destination&to[]=destination2@example.com&toname[]=Destination2&subject=Example_Subject&
    text=testingtextbody&from=info@domain.com

The Java code for making such a call might look like:

    public String send(String from, String to, String subject, String body) throws ClientProtocolException, URISyntaxException, DestinationException, IOException {
        String extraURL = "mail.send.json";
        return makeAPIPOSTCall(extraURL, makeParams(from, to, subject, body));
    }

    private List<NameValuePair> makeParams(String from, String to, String subject, String body) {
        List<NameValuePair> params = new ArrayList<NameValuePair>();
        params.add(new BasicNameValuePair("from", from));
	
        ArrayList<String> tos = new ArrayList<String>();
        ArrayList<String> toNames = new ArrayList<String>();
		
        InternetAddress[] toAddresses;
        try {
            toAddresses = InternetAddress.parse(to);
            for (int i = 0; i < toAddresses.length; i++) {
        	tos.add(toAddresses[i].getAddress());
        	toNames.add(toAddresses[i].getPersonal() == null ? toAddresses[i].getAddress() : toAddresses[i].getPersonal());
            }
        } catch (AddressException e) {
            e.printStackTrace();
        }

        for (int i = 0; i < tos.size(); i++) {
        	params.add(new BasicNameValuePair("to[]", tos.get(i)));
        	params.add(new BasicNameValuePair("toname[]", toNames.get(i)));
        }
		
        params.add(new BasicNameValuePair("subject", subject));
        params.add(new BasicNameValuePair("text", body));
        		
        return params;
    }

    public String makeAPIPOSTCall(String extraURL, List<NameValuePair> params) 
			throws ClientProtocolException, URISyntaxException, DestinationException, IOException {
        params.add(new BasicNameValuePair("api_user", "<<your_sendgrid_username>>));
        params.add(new BasicNameValuePair("api_key", "<<your_sendgrid_password>>"));
	
        String url = sendgridDestination.getURI() + extraURL;
        HttpClient client = sendgridDestination.createHttpClient();
        HttpConnectionParams.setConnectionTimeout(client.getParams(), 10000);
		
        HttpPost request = new HttpPost(url);
        request.setEntity(new UrlEncodedFormEntity(params, "UTF-8"));
		
        HttpResponse response = client.execute(request);
        return EntityUtils.toString(response.getEntity());
    }
   
For a more elaborate example, please have a look at the files named _HttpMail.java_ and _SendgridClient.java_ within the web-api folder of this repository.

## <a name='sendgrid_library_example'></a> Sending emails using Sendgrid's Java library

Sendgrid offers a Java library for sending emails that can be found [here](https://github.com/sendgrid/sendgrid-java). Their GitHub repository has a great set of examples, however, some particularities need to be handled before the library is used on HCP.

First of all, include the Java library in your application. If you have a Maven project, the easiest way is by including the following dependency in the pom.xml file:

    <dependency>
        <groupId>com.sendgrid</groupId>
        <artifactId>sendgrid-java</artifactId>
        <version>2.2.2</version>
    </dependency>

There is a small issue, in the sense that Sendgrid's library uses a `CloseableHttpClient`, whereas the HCP Connectivity Service API does not accommodate that. Therefore, we need to use a workaround. The idea is to get the proxy configuration specific to our Sendgrid HTTP destination, in order to create a legitimate (in the sense that is allowed to make http calls) `CloseableHttpClient` to pass to the Sendgrid library. For that we need the [ConnectivityConfiguration API](https://help.hana.ondemand.com/javadoc/com/sap/core/connectivity/api/configuration/ConnectivityConfiguration.html)(you may find further explanations [here](https://help.hana.ondemand.com/help/frameset.htm?474eae1b69c9434b9dce0314b8d2b6b1.html)). Please add the following lines to your web.xml file.

    <resource-ref>
        <res-ref-name>connectivityConfiguration</res-ref-name>
        <res-type>com.sap.core.connectivity.api.configuration.ConnectivityConfiguration</res-type>
    </resource-ref>

After that, in your code, you have to create a `CloseableHttpClient` like this:

    public static final String SENDGRID_API_DESTINATION = "SendgridAPI";

    private CloseableHttpClient makeClient() throws Exception {
        Context ctx = new InitialContext();
        connectivityConfiguration = (ConnectivityConfiguration) ctx.lookup("java:comp/env/connectivityConfiguration");
        destConfiguration = connectivityConfiguration.getConfiguration(SENDGRID_API_DESTINATION);

        String proxyType = destConfiguration.getProperty("ProxyType");
        HttpHost proxy = getProxy(proxyType);
        if (proxy == null)
            throw new Exception("Unable to get system proxy");
        CloseableHttpClient newClient = HttpClientBuilder.create().setProxy(proxy).build();
        return newClient;
    }

    private HttpHost getProxy(String proxyType) {
        String proxyHost = null;
        int proxyPort = 0;
        if (proxyType.equals("Internet")) {
            // Get proxy for internet destinations
            proxyHost = System.getProperty("http.proxyHost");
            proxyPort = Integer.parseInt(System.getProperty("http.proxyPort"));
            return new HttpHost(proxyHost, proxyPort);
        }
        return null;
    }

Finally you may use Sendgrid's Java library (please note that you first need to generate an API key from the Sendgrid dashboard) to use the library:

    private String SENDGRID_API_KEY = "<<your_sendgrid_api_key>>";
    
    Sendgrid sendgrid = new SendGrid(SENDGRID_API_KEY);
    try {
        sendgrid.setClient(makeClient());
    } catch (Exception e) {
        e.printStackTrace();
    }

After this, please follow the examples given [here](https://github.com/sendgrid/sendgrid-java).

