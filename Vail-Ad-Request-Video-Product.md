```mermaid
flowchart TB
    subgraph VAIL-ALE
        ALE_HTTP_ROUTING(HTTP Routing)
        ALE_V1_VIDEO_VAST(/v1/video/vast)
        ALE_V1_VIDEO_VAST_PARSE(Parse Query Parameters)

        ALE_LOOKUP_TABLE(Load Database Supply Configuration)
        ALE_TABLE_CACHE(Table Cache:<br/>supply<br/>ssai<br/>ad_server)
        ALE_CLEAN_QUERY_PARAMS(Clean Query Parameters:<br/>Deduplicate<br/>Normalize<br/>Validate)

        ALE_CREATE_BID_REQUEST(Create and Send Bid Requests)
        ALE_BID_RESPONSE_PARSE(Parse Bid Responses)
        ALE_HAS_BID{Has Ads?}
        ALE_CREATE_AD_RESPONSE(Create VAST Ad Response<br/>Create VAIL Events<br/>Inject Vail Events into Ad Response)
        ALE_CREATE_LLD(Create Log Level Data Records)
        ALE_HTTP_RESPONSE(HTTP Respond)
        ALE_KINESIS_CLIENT(Kinesis Client)

        LOAD_CACHE_JOB(Load Caches Job</br>Runs every 15min +/- 5min)

        %% Endpoint Entry point
        ALE_HTTP_ROUTING --> ALE_V1_VIDEO_VAST
        ALE_V1_VIDEO_VAST --> ALE_V1_VIDEO_VAST_PARSE
        ALE_V1_VIDEO_VAST_PARSE --> ALE_LOOKUP_TABLE
        ALE_LOOKUP_TABLE --> ALE_TABLE_CACHE
        ALE_TABLE_CACHE --> ALE_CLEAN_QUERY_PARAMS
        ALE_CLEAN_QUERY_PARAMS --> ALE_CREATE_BID_REQUEST

        ALE_BID_RESPONSE_PARSE --> ALE_HAS_BID
        ALE_HAS_BID -- Yes --> ALE_CREATE_AD_RESPONSE
        ALE_CREATE_AD_RESPONSE --> ALE_HTTP_RESPONSE
        ALE_HAS_BID -- No --> ALE_HTTP_RESPONSE

        ALE_HTTP_RESPONSE -- async --> ALE_CREATE_LLD
        ALE_CREATE_LLD -- async --> ALE_KINESIS_CLIENT

        %% Cache Load Job
        LOAD_CACHE_JOB -- Update on load --> ALE_TABLE_CACHE
    end

    subgraph VAIL-IPA
        IPA_HTTP_ROUTING(HTTP Routing+Parsing)
        IPA_V1_EVENT(/v1/event)
        IPA_EVENT_AUTHENTICITY(Verify Event Authenticity)
        IPA_CREATE_LLD(Create Log Level Data lld.ad_event Record)
        IPA_KINESIS_CLIENT(Kinesis Client)
        IPA_HTTP_RESPONSE(HTTP Respond)

        IPA_HTTP_ROUTING --> IPA_V1_EVENT
        IPA_V1_EVENT --> IPA_EVENT_AUTHENTICITY
        IPA_EVENT_AUTHENTICITY --> IPA_CREATE_LLD
        IPA_CREATE_LLD -- async --> IPA_HTTP_RESPONSE
        IPA_CREATE_LLD --async --> IPA_KINESIS_CLIENT
    end

    SSAI_START[[SSAI Vendor]]
    SSAI_MIDDLE[[SSAI Vendor]]
    SSAI_END[[SSAI Vendor]]
    CDN[[CDN]]
    HLS_DASH_STREAM(HLS or DASH Stream)
    TV[[TV]]
    POSTGRES[[Postgres<br/>supply<br/>ssai<br/>ad_server]]
    ADSERVER_SS[[External Ad Server<br/>Spring Serve]]
    ADSERVER_APS[[External Ad Server<br/>Amazon Publisher Services]]
    S3[[S3 Bucket vail-lld]]

    HAS_AD_TO_PLAY{Pod has Ads?}
    NO_AD_END[[End]]

    %% Postgres cache load
    POSTGRES -- Load tables:<br/>supply<br/>ssai<br/>ad_server --> LOAD_CACHE_JOB

    %% Stream Entry point
    HLS_DASH_STREAM -- Ingest --> SSAI_START
    SSAI_START -- For each ad break</br>Ad Request --> ALE_HTTP_ROUTING

    %% Ad Server Bid Request Async/Await
    ALE_CREATE_BID_REQUEST -- async HTTP VAST Bid Request --> ADSERVER_SS
    ADSERVER_SS -- await HTTP VAST Bid Response --> ALE_BID_RESPONSE_PARSE

    ALE_CREATE_BID_REQUEST -- async HTTP APS JSON Bid Request --> ADSERVER_APS
    ADSERVER_APS -- await HTTP APS JSON Bid Response --> ALE_BID_RESPONSE_PARSE

    %% Create Log Level Data ALE
    ALE_KINESIS_CLIENT -- Produce records:<br/>lld.ad_request<br/>lld.aps<br/>lld.supply_validation --> KINESIS

    %% HTTP Response to SSAI+TV
    ALE_HTTP_RESPONSE --> SSAI_MIDDLE
    TV -- Get Updated HLS/Dash Manifest --> SSAI_MIDDLE
    SSAI_MIDDLE -- Store encoded Ad media --> CDN
    TV -- Fetch Content and Ad Media --> CDN
    SSAI_MIDDLE --> HAS_AD_TO_PLAY
    HAS_AD_TO_PLAY -- Yes, Play Ad and Fire Vail Events --> IPA_HTTP_ROUTING
    HAS_AD_TO_PLAY -- No --> NO_AD_END

    %% Create Log Level Data IPA
    IPA_KINESIS_CLIENT -- Produce records:<br/>lld.ad_event --> KINESIS
    IPA_HTTP_RESPONSE --> SSAI_END

    %% ETL
    5_MIN_BATCHES --> S3
    S3 --> DATA_PIPELINE

    subgraph BRECK
      DATA_PIPELINE
    end
```