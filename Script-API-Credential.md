# Credential Settings

## type

**Description**

This parameter describes the type of authentication.

**Example**

    type: SESSION

## key

**Description**

The name of the authentication key. This may be different depending on the type of authentication.

**Example**

    key: X-Qlik-Session-ser

## value

**Description**

The value of the authentication key. This may be different depending on the type of authentication.

**Example**

    value: 936DA01F-9ABD-4D9D-80C7-02AF85C822A8

## cert

**Description**

The path to a certificate that is needed to connect. Again, this depends on the connection type.

**Example**

    cert: %appdata%\AnalyticsGate\AGR\certificates\serconnector.pem

## privateKey

**Description**

The path to the private key that is needed to connect. Again, this depends on the connection type.

**Example**

    privateKey: %appdata%\AnalyticsGate\AGR\certificates\serconnector_private.key
