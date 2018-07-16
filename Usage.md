## Sword V2 end points serviced by the willow_sword engine

Reference: [Sword v2 profile](http://swordapp.github.io/SWORDv2-Profile/SWORDProfile.html)

1. GET Hyrax get service document
    ```
    https://hyrax.digitalnest.co.uk/sword/service_document
    ```
    HEADERS (optional)
    ```
    Content-Type: application/xml
    ```
    RESPONSE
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
