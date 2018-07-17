## Sword V2 end points serviced by the willow_sword engine
### Integrator: Hyrax V2

Reference: [Sword v2 profile](http://swordapp.github.io/SWORDv2-Profile/SWORDProfile.html)

1. **GET** Hyrax get service document
    ```
    https://hyrax.digitalnest.co.uk/sword/service_document
    ```
    HEADERS
    ```
    Content-Type: application/xml
    ```
    BODY
    ```
    ```
    CURL REQUEST
    ```
    curl --request GET \
      --url https://hyrax.digitalnest.co.uk/sword/service_document \
      --header 'Content-Type: application/xml'
    ```
    EXAMPLE RESPONSE
    ```
    200 OK

    <service xmlns:atom="http://www.w3.org/2005/Atom" xmlns:dcterms="http://purl.org/dc/terms/" xmlns:sword="http://purl.org/net/sword/terms/" xmlns="http://www.w3.org/2007/app">
        <sword:version>2.0</sword:version>
        <workspace collections="1">
            <atom:title>Hyrax Sword V2 server</atom:title>
            <collection href="http://hyrax.digitalnest.co.uk/sword/collections/default">
                <atom:title>Default collection</atom:title>
                <accept>*/*</accept>
                <accept alternate="multipart-related">*/*</accept>
                <sword:collectionPolicy>TODO: Collection Policy</sword:collectionPolicy>
                <dcterms:abstract></dcterms:abstract>
                <sword:mediation>true</sword:mediation>
                <sword:treatment>TODO: Treatment description</sword:treatment>
                <sword:acceptPackaging>http://purl.org/net/sword/package/SimpleZip</sword:acceptPackaging>
                <sword:acceptPackaging>http://purl.org/net/sword/package/BagIt</sword:acceptPackaging>
                <sword:acceptPackaging>http://purl.org/net/sword/package/Binary</sword:acceptPackaging>
            </collection>
        </workspace>
    </service>
    ```

2. **GET** Hyrax get collection 
    ```
    https://hyrax.digitalnest.co.uk/sword/collections/default
    ```
    HEADERS
    ```
    Content-Type: application/xml
    ```
    BODY
    ```
    ```
    CURL REQUEST
    ```
    curl --request GET \
      --url https://hyrax.digitalnest.co.uk/sword/collections/default \
      --header 'Content-Type: application/xml'
    ```
    EXAMPLE RESPONSE
    ```
    200 OK

    <feed xmlns="http://www.w3.org/2005/Atom">
      <title>Default collection</title>
      <link rel="edit" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works"/>
      <entry>
        <content rel="src" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/dn39x152w"/>
        <link rel="edit" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/dn39x152w/file_sets"/>
      </entry>
      <entry>
        <content rel="src" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/1g05fb60f"/>
        <link rel="edit" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/1g05fb60f/file_sets"/>
      </entry>
      <entry>
        <content rel="src" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/jh343s28d"/>
        <link rel="edit" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/jh343s28d/file_sets"/>
      </entry>
      <entry>
        <content rel="src" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/z316q156s"/>
        <link rel="edit" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/z316q156s/file_sets"/>
      </entry>
      <entry>
        <content rel="src" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/44558d285"/>
        <link rel="edit" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/44558d285/file_sets"/>
      </entry>
    </feed>
    ```

3.  **POST** Hyrax new work - metadata only 
    ```
    https://hyrax.digitalnest.co.uk/sword/collections/default/works
    ```
    HEADERS
    ```
    Content-Type: application/xml
    Packaging: application/atom+xml;type=entry
    In-Progress: false
    On-Behalf-Of: hyrax@testinstance
    Content-Disposition: attachment; filename=metadata.xml
    ```
    BODY<br/>
    binary file [dc.xml](https://github.com/CottageLabs/willow_sword/blob/master/spec/fixtures/dc.xml)

    CURL REQUEST
    ```
    curl --request POST \
      --url https://hyrax.digitalnest.co.uk/sword/collections/default/works \
      --header 'Content-Disposition: attachment; filename=metadata.xml' \
      --header 'Content-Type: application/xml' \
      --header 'In-Progress: false' \
      --header 'On-Behalf-Of: hyrax@testinstance' \
      --header 'Packaging: application/atom+xml;type=entry' \
      --data-binary @dc.xml
    ```
    EXAMPLE RESPONSE
    ```
    201 Created

    <feed xmlns="http://www.w3.org/2005/Atom">
      <title>Title, Test record with only metadata</title>
      <content rel="src" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/jm214p12r"/>
      <link rel="edit" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/jm214p12r/file_sets"/>
    </feed>
    ```

4. **POST** Hyrax new work - DC metadata and file in zip 
    ```
    https://hyrax.digitalnest.co.uk/sword/collections/default/works
    ```
    HEADERS
    ```
    Content-Type: application/zip
    Packaging: http://purl.org/net/sword/package/BagIt
    In-Progress: false
    On-Behalf-Of: hyrax@testinstance
    Content-Disposition: attachment; filename=testPackage.zip
    ```
    BODY<br/>
    binary file [testpackage.zip](https://github.com/CottageLabs/willow_sword/blob/master/spec/fixtures/testPackage.zip). The zip file should contain a metadata file called _metadata.xml_

    CURL REQUEST
    ```
    curl --request POST \
      --url https://hyrax.digitalnest.co.uk/sword/collections/default/works/ \
      --header 'Content-Disposition: attachment; filename=testPackage.zip' \
      --header 'Content-Type: application/zip' \
      --header 'In-Progress: false' \
      --header 'On-Behalf-Of: hyrax@testinstance' \
      --header 'Packaging: http://purl.org/net/sword/package/BagIt' \
      --data-binary @testPackage.zip

    ```
    EXAMPLE RESPONSE
    ```
    201 Created

    <feed xmlns="http://www.w3.org/2005/Atom">
      <title>Test record 3</title>
      <content rel="src" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/2z10wq20d"/>
      <link rel="edit" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/2z10wq20d/file_sets"/>
    </feed>
    ```

5. **POST** Hyrax new work - binary deposit with a bagit zip file 
    ```
    https://hyrax.digitalnest.co.uk/sword/collections/default/works
    ```
    HEADERS
    ```
    Content-Type: application/zip
    Packaging: http://purl.org/net/sword/package/BagIt
    Content-Disposition: attachment; filename=testPackage1InBagit.zip
    Content-MD5: c058e3a3eba263df481ebf69ba2305f7
    ```
    BODY<br/>
    binary file [zip file of testPackageInBagit](https://github.com/CottageLabs/willow_sword/tree/master/spec/fixtures/testPackageInBagit). The data should contain a metadata file called _metadata.xml_

    CURL REQUEST
    ```
    curl --request POST \
      --url https://hyrax.digitalnest.co.uk/sword/collections/default/works \
      --header 'Content-Disposition: attachment; filename=testPackage1InBagit.zip' \
      --header 'Content-MD5: c058e3a3eba263df481ebf69ba2305f7' \
      --header 'Content-Type: application/zip' \
      --header 'Packaging: http://purl.org/net/sword/package/BagIt' \
      --data-binary @testPackageInBagit.zip

    ```
    EXAMPLE RESPONSE
    ```
    201 Created

    <feed xmlns="http://www.w3.org/2005/Atom">
      <title>Test record 1</title>
      <content rel="src" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/5425k968s"/>
      <link rel="edit" href="http://hyrax.digitalnest.co.uk/sword/collections/default/works/5425k968s/file_sets"/>
    </feed>
    ```
