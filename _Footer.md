Service service = new org.apache.axis.client.Service();

            String urlString = "http://localhost:81/pollerWs_V2_test/services/DiagResService?wsdl";

            URL url = new URL(urlString);

            DiagResServiceSoapBindingStub client = new DiagResServiceSoapBindingStub(url, service);

//            client.setTimeout(timeout * 1000);
            CMInfoVO response = client.getCMDataIp("0c:f8:93:21:af:f2", "OFSC");
            
            System.out.println(response.toString());