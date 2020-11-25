This fork of rocksdb-cloud is specific for AWS S3 backend. This build was tested on OSX (will try to make it work on Linux).
##### Modification
1. Modified CMakeList.txt to include AWS dependencies 
2. Modified CMakeList.txt to include rocks-db cloud code (the default CMake only builds rocks DB without cloud support)
3. Modified CMakeList.txt to add "rocks_cloud_example" to build a sample test with cloud support
4. Fixed a issue in current rocksdb-cloud code ([Issue](https://github.com/rockset/rocksdb-cloud/issues/100))

### Build AWS SDK
Since we are using AWS S3 as RocskDB-Cloud backend, we need AWS SDK to build.
```
# Checkout AWS SDK
git clone https://github.com/aws/aws-sdk-cpp.git
git checkout tags/1.7.150

# Make a build dir to run CMake
cd aws-sdk-cpp
mkdir build

cmake .. -DENABLE_TESTING=OFF -DAUTORUN_UNIT_TESTS=OFF -DCMAKE_BUILD_TYPE=Release '-DBUILD_ONLY=s3;kinesis;transfer' -DBUILD_SHARED_LIBS=OFF -DCMAKE_CXX_FLAGS="-Wno-deprecated-declarations"

# This will install AWS in you /usr/local
make -j8 install

```

### Build RocksDB with AWS S3 support
Clone this repository to build. These steps will build rocksdb lib with AWS S3 support.
```
cd rocksdb-cloud
mkdir build
cmake ..
make install
```
Once you are done you can test it by running a example app `./rocks_cloud_example `
```
You need to create a S3 bucket "<some_prefix>.<some_suffix>"

export AWS_ACCESS_KEY_ID=<>
export AWS_SECRET_ACCESS_KEY=<>
export AWS_REGION=<>
export BUCKET_SUFFIX=<some_suffix>
export BUCKET_PREFIX=<some_prefix>.
export DB_PATH=<any dir - you will have to create this path in your local system before you run this sample>
	
NOTE - you need to put a "." at the end of <some_prefix>
```

### Building your own application
Take a look at the sample code `cloud/examples/cloud_durable_example_with_env_var.cc`. I assume that you can setup your own CMake project. Given below are the dependencies you will have to add.
```
# OSX specific framework 
if (APPLE)
  set(MAC_CORE_FRAMEWORK
          "-framework CoreFoundation"
          "-framework CoreFoundation"
          "-framework CoreGraphics"
          "-framework CoreData"
          "-framework CoreText"
          "-framework Security"
          "-framework Foundation"
          "-Wl,-U,_MallocExtension_ReleaseFreeMemory"
          "-Wl,-U,_ProfilerStart"
          "-Wl,-U,_ProfilerStop"
          )
else ()
  set(MAC_CORE_FRAMEWORK "")
endif ()

target_link_libraries(
            <your app targer>
            LINK_PRIVATE
            -laws-checksums
            -laws-cpp-sdk-kinesis
            -laws-cpp-sdk-s3
            -laws-cpp-sdk-transfer
            -laws-cpp-sdk-core
            -laws-c-event-stream
            -laws-c-common
            -laws-checksums
            -lcurl
            -lbz2
            -lzstd
            -ljemalloc
            -lsnappy
            -lz
            ${MAC_CORE_FRAMEWORK}
            <rocksdb lib>

)
```