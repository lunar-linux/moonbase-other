export GOENV=off GOWORK=off GOTOOLCHAIN=local &&

export GOMODCACHE=/var/cache/lunar-build/go/modules &&
export GOCACHE=/var/cache/lunar-build/go/build &&
export GOPATH="$PWD/.lss-go" &&
export GOBIN="$GOPATH/bin" &&

export GOPROXY=https://proxy.golang.org GONOPROXY=none &&
export GOSUMDB=sum.golang.org GONOSUMDB=none &&
export GOFLAGS="-buildmode=pie -trimpath -mod=readonly -modcacherw" &&

(umask 077 && mkdir -p "$GOMODCACHE" "$GOCACHE" "$GOBIN") &&

go env -json GOPATH GOBIN GOMODCACHE GOCACHE GOTOOLCHAIN GOPROXY GOSUMDB &&

go_manifest=$(sha256sum go.mod go.sum) &&

go mod download &&
GOPROXY=off go mod verify &&

echo "LSS_GO_CACHE=PASS" &&

(cd cmd/shfmt && GOPROXY=off go build .) &&

test "$go_manifest" = "$(sha256sum go.mod go.sum)" &&
echo "LSS_GO_MANIFEST_UNCHANGED=PASS" &&

prepare_install &&

install -Dm755 cmd/shfmt/shfmt /usr/bin/shfmt
