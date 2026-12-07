<!DOCTYPE html>
<html lang="id"><head><script data-bard-client-injected="true">(function(firebaseConfig, initialAuthToken, appId) {
        window.__firebase_config = firebaseConfig;
        window.__initial_auth_token = initialAuthToken;
        window.__app_id = appId;
            })("\n{\n  \"apiKey\": \"AIzaSyCqyCcs2R2e7AegGjvFAwG98wlamtbHvZY\",\n  \"authDomain\": \"bard-frontend.firebaseapp.com\",\n  \"projectId\": \"bard-frontend\",\n  \"storageBucket\": \"bard-frontend.firebasestorage.app\",\n  \"messagingSenderId\": \"175205271074\",\n  \"appId\": \"1:175205271074:web:2b7bd4d34d33bf38e6ec7b\"\n}\n","eyJhbGciOiJSUzI1NiIsImtpZCI6ImU1MzJlZTE3NDhmMzVlYzA5NDhjNzI4ODgzMWYwYjZmZTU3OThhZWIiLCJ0eXAiOiJKV1QifQ.eyJzdWIiOiJmaXJlYmFzZS1hZG1pbnNkay1mYnN2Y0BiYXJkLWZyb250ZW5kLmlhbS5nc2VydmljZWFjY291bnQuY29tIiwiYXVkIjoiaHR0cHM6Ly9pZGVudGl0eXRvb2xraXQuZ29vZ2xlYXBpcy5jb20vZ29vZ2xlLmlkZW50aXR5LmlkZW50aXR5dG9vbGtpdC52MS5JZGVudGl0eVRvb2xraXQiLCJ1aWQiOiIwNzYxOTI0MzY0NTIwMzQyNzc1NCIsImlzcyI6ImZpcmViYXNlLWFkbWluc2RrLWZic3ZjQGJhcmQtZnJvbnRlbmQuaWFtLmdzZXJ2aWNlYWNjb3VudC5jb20iLCJjbGFpbXMiOnsiYXBwSWQiOiJjXzM0ODcxMzQwOGRmNTAyNzZfaW5kZXguaHRtbC01MTYifSwiZXhwIjoxNzk2NjMwMzY2LCJpYXQiOjE3OTY2MjY3NjYsImFsZyI6IlJTMjU2In0.AbWMZt4QHBIPFjrrAI6CC4ZqltxquX52kGghIt_LJbjO4Vo92qpVWRt5CZ3uF8uMq9n14EXJFgo0YdPjwQIlJpuS32mNV33_WqYiN6t09kib2OSOdRK5Bq8UsOXPuAJ-64rmYorZKdk2AKHAbn-ZepYwpMpg1D2x9Xod2NChRSX1KRdrTX2n35tLEGz-FFRgBNcGsMYx2JG3JKtIpTrJcwbBYMA7zYErKeeeKc-MEDAb1WTdTZebhxO0__Pt8sPxgZjweflospUdZzmtLr2gFxKcOXgAM_HP4eXf8u1PJC_NjpAU_naYV_X1h23BOd0sjaQRgVv4L9dbzKfzElJOpw","c_348713408df50276_index.html-516")</script><script data-bard-client-injected="true">
  document.addEventListener('input', (event) => {
    if (event.target && (event.target.isContentEditable || event.target.hasAttribute('contenteditable'))) {
      const clonedDoc = document.cloneNode(true);
      const injectedScripts = clonedDoc.querySelectorAll('[data-bard-client-injected="true"]');
      injectedScripts.forEach(el => el.remove());
      window.parent.postMessage({
        type: 'inlineEdit',
        html: '<!DOCTYPE html>\n' + clonedDoc.documentElement.outerHTML
      }, '*');
    }
  });
</script><script data-bard-client-injected="true">(function(){'use strict';window.addEventListener("message",a=>{a.data&&a.data.type==="SUPPLEMENTAL_DATA_UPDATE"&&window.dispatchEvent(new CustomEvent("supplementaldataupdate",{detail:a.data.data}))});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const SCROLL_KEYS = new Set([
    'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight',
    ' ', 'Spacebar', 'PageUp', 'PageDown', 'Home', 'End',
  ]);
  const HORIZONTAL_KEYS = new Set(['ArrowLeft', 'ArrowRight']);

  function isTextEntryTarget(target) {
    if (!target) return false;
    const tagName = target.tagName;
    return tagName === 'INPUT' || tagName === 'TEXTAREA' ||
        tagName === 'SELECT' || target.isContentEditable === true;
  }

  // An element absorbs the key only if it both overflows on the axis being
  // scrolled and is configured to scroll on that axis. The cheap dimension
  // test runs first because getComputedStyle forces a style recalc, and this
  // runs on every keypress. Each axis is read from its own longhand: the
  // 'overflow' shorthand serializes as two values when the axes differ, which
  // is the common 'overflow-x: hidden; overflow-y: auto' pane.
  function canScroll(node, horizontal) {
    const overflows = horizontal ? node.scrollWidth > node.clientWidth
                                 : node.scrollHeight > node.clientHeight;
    if (!overflows) return false;
    const style = window.getComputedStyle(node);
    const overflow = horizontal ? style.overflowX : style.overflowY;
    return overflow === 'auto' || overflow === 'scroll';
  }

  // Walks up from the event target so nested scrollers keep their behavior.
  // <body> is included because pages that pin the root height make it the
  // scroll container.
  function hasScrollableAncestor(target, horizontal) {
    let node = target;
    while (node && node !== document.documentElement) {
      if (canScroll(node, horizontal)) return true;
      node = node.parentElement;
    }
    return false;
  }

  function rootCanScroll(horizontal) {
    const scroller = document.scrollingElement || document.documentElement;
    if (!scroller) return false;
    // Tolerate a pixel of rounding so subpixel layouts do not look scrollable.
    return horizontal ? scroller.scrollWidth > window.innerWidth + 1
                      : scroller.scrollHeight > window.innerHeight + 1;
  }

  window.addEventListener('keydown', function(event) {
    if (!SCROLL_KEYS.has(event.key)) return;
    if (event.defaultPrevented) return;
    // Alt and Meta turn arrows into browser history navigation, and Ctrl is
    // reserved for shortcuts, so none of them are scroll intent.
    if (event.altKey || event.metaKey || event.ctrlKey) return;

    const target = event.target;
    if (isTextEntryTarget(target)) return;

    // Anything that can still absorb the scroll gets to keep it.
    const horizontal = HORIZONTAL_KEYS.has(event.key);
    if (rootCanScroll(horizontal)) return;
    if (hasScrollableAncestor(target, horizontal)) return;

    event.preventDefault();
  }, {capture: true, passive: false});
})();</script><script data-bard-client-injected="true">(function() {
  // Ensure this script is executed only once
  if (window.firebaseAuthBridgeScriptLoaded) {
    return;
  }
  window.firebaseAuthBridgeScriptLoaded = true;

  let nextTokenPromiseId = 0;

  // Stores { resolve, reject } for ongoing token requests
  const pendingTokenPromises = {};

  // Listen for messages from the Host Application
  window.addEventListener('message', function(event) {

    const messageData = event.data;

  if (messageData && messageData.type === 'RESOLVE_NEW_FIREBASE_TOKEN') {
      const { success, token, error, promiseId } = messageData ?? {};
      if (pendingTokenPromises[promiseId]) {
        if (success) {
          pendingTokenPromises[promiseId].resolve(token);
        } else {
          pendingTokenPromises[promiseId].reject(new Error(error || 'Token refresh failed from host.'));
        }
        delete pendingTokenPromises[promiseId];
      }
    }
  });

  // Expose a function for the Generated App to request a new Firebase token
  window.requestNewFirebaseToken = function() {
    const currentPromiseId = nextTokenPromiseId++;
    const promise = new Promise((resolve, reject) => {
      pendingTokenPromises[currentPromiseId] = { resolve, reject };
    });
    if (window.parent && window.parent !== window) {
      window.parent.postMessage({
        type: 'REQUEST_NEW_FIREBASE_TOKEN',
        promiseId: currentPromiseId
      }, '*');
    } else {
      pendingTokenPromises[currentPromiseId].reject(new Error('No parent window to request token from.'));
      delete pendingTokenPromises[currentPromiseId];
    }
    return promise;
  };
})();</script><script data-bard-client-injected="true">
let realOriginalGetUserMedia = null;
if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
  realOriginalGetUserMedia = navigator.mediaDevices.getUserMedia.bind(navigator.mediaDevices);
}

(function() {
  if (navigator.mediaDevices && navigator.mediaDevices.__proto__) {
    try {
      Object.defineProperty(navigator.mediaDevices.__proto__, 'getUserMedia', {
        get: function() {
          return undefined; // Or throw an error
        },
        configurable: false
      });
    } catch (error) {
      console.error("Error defining prototype getter:", error);
    }
  }
})();

(function() {
  const pendingMediaResolvers = {};
  let nextMediaPromiseId = 0;

  function requestMediaPermissions(constraints) {
    const mediaPromiseId = nextMediaPromiseId++;
    const promise = new Promise((resolve, reject) => {
      pendingMediaResolvers[mediaPromiseId] = (granted) => {
        delete pendingMediaResolvers[mediaPromiseId];
        resolve(granted);
      };
    });

    window.parent.postMessage({
      type: 'requestMediaPermission',
      constraints: constraints,
      promiseId: mediaPromiseId,
    }, '*');

    return promise;
  }

  let originalGetUserMedia = realOriginalGetUserMedia;

  function interceptGetUserMedia() {
    if (navigator.mediaDevices) {
      Object.defineProperty(navigator.mediaDevices, 'getUserMedia', {
        value: function(constraints) {
          return requestMediaPermissions(constraints).then((granted) => {
            if (granted) {
              if (originalGetUserMedia) {
                return originalGetUserMedia(constraints);
              } else {
                throw new Error("Original getUserMedia not available.");
              }
            } else {
              throw new DOMException('Permission denied', 'NotAllowedError');
            }
          });
        },
        writable: false,
        configurable: false
      });
    }
  }

  interceptGetUserMedia();

  const observer = new MutationObserver(function(mutationsList, observer) {
    for (const mutation of mutationsList) {
      if (mutation.type === 'reconfigured' && mutation.name === 'getUserMedia' && mutation.object === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'attributes' && mutation.attributeName === 'getUserMedia' && mutation.target === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'childList' && mutation.addedNodes) {
        mutation.addedNodes.forEach(node => {
          if (node === navigator.mediaDevices) {
            interceptGetUserMedia();
          }
        });
      }
    }
  });

  function interceptSpeechRecognition() {
    if (!window.SpeechRecognition && !window.webkitSpeechRecognition) {
      return;
    }

    const OriginalSpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;

    const SpeechRecognitionWrapper = function(...args) {
      const recognizer = new OriginalSpeechRecognition(...args);
      const originalStart = recognizer.start.bind(recognizer);

      recognizer.start = function() {
        requestMediaPermissions({ audio: true }).then(granted => {
          if (granted) {
            originalStart();
          } else {
            const errorEvent = new SpeechRecognitionErrorEvent('error');
            errorEvent.error = 'not-allowed'; // This is the standard error for permission denial.
            recognizer.dispatchEvent(errorEvent);
          }
        });
      };

      return recognizer;
    };

    SpeechRecognitionWrapper.prototype = OriginalSpeechRecognition.prototype;
    SpeechRecognitionWrapper.prototype.constructor = SpeechRecognitionWrapper;

    if (window.SpeechRecognition) {
      window.SpeechRecognition = SpeechRecognitionWrapper;
    }
    if (window.webkitSpeechRecognition) {
      window.webkitSpeechRecognition = SpeechRecognitionWrapper;
    }
  }

  interceptSpeechRecognition();

  window.addEventListener('message', function(event) {
    if (event.data) {
      if (event.data.type === 'resolveMediaPermission') {
        const { promiseId, granted } = event.data;
        if (pendingMediaResolvers[promiseId]) {
          pendingMediaResolvers[promiseId](granted);
        }
      }
    }
  });

})();</script><script ws-interception-config="{&quot;parentOrigin&quot;:&quot;https://gemini.google.com&quot;,&quot;proxiedDomains&quot;:[]}" data-bard-client-injected="true">(function(){'use strict';var u=typeof Object.defineProperties=="function"?Object.defineProperty:function(b,d,e){if(b==Array.prototype||b==Object.prototype)return b;b[d]=e.value;return b};function v(b){b=["object"==typeof globalThis&&globalThis,b,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var d=0;d<b.length;++d){var e=b[d];if(e&&e.Math==Math)return e}throw Error("Cannot find global object");}var w=v(this);
function y(b,d){if(d)a:{var e=w;b=b.split(".");for(var h=0;h<b.length-1;h++){var k=b[h];if(!(k in e))break a;e=e[k]}b=b[b.length-1];h=e[b];d=d(h);d!=h&&d!=null&&u(e,b,{configurable:!0,writable:!0,value:d})}}function z(b){function d(h){return b.next(h)}function e(h){return b.throw(h)}return new Promise(function(h,k){function m(n){n.done?h(n.value):Promise.resolve(n.value).then(d,e).then(m,k)}m(b.next())})}y("globalThis",function(b){return b||w});/*

 Copyright The Closure Library Authors.
 SPDX-License-Identifier: Apache-2.0
*/
function A(b,d){function e(){}e.prototype=d.prototype;b.i=d.prototype;b.prototype=new e;b.prototype.constructor=b;b.h=function(h,k,m){for(var n=Array(arguments.length-2),p=2;p<arguments.length;p++)n[p-2]=arguments[p];return d.prototype[k].apply(h,n)}};function B(b,d,e="*"){function h(a){if(typeof a==="string")return F.encode(a).buffer;if(a instanceof ArrayBuffer)return a.slice(0);if(ArrayBuffer.isView(a))return a.buffer.slice(a.byteOffset,a.byteOffset+a.byteLength);throw Error("Invalid data type");}function k(a){a=h(a);var f={type:"send",data:new Uint8Array(a)},g;(g=r)==null||g.postMessage(f,[a])}function m(){if(!r)throw Error("Data port not captured yet.");r.onmessage=a=>{if(a.data.type==="message"){a=new MessageEvent("message",{data:G.decode(a.data.data)});
let f;(f=c.onmessage)==null||f.call(c,a);c.dispatchEvent(a)}}}function n(){if(!t)throw Error("Control port not captured yet.");t.onmessage=a=>{switch(a.data.type){case "open":l=1;var f=new Event("open"),g;(g=c.onopen)==null||g.call(c,f);c.dispatchEvent(f);q.forEach(H=>{k(H)});q=[];break;case "close":g=a.data;l=3;g=new CloseEvent("close",{code:g.code,reason:g.reason,wasClean:g.wasClean});(f=c.onclose)==null||f.call(c,g);c.dispatchEvent(g);break;case "error":l=3;f=new Event("error");let x;(x=c.onerror)==
null||x.call(c,f);c.dispatchEvent(f)}}}function p(a){return z(function*(){var f=new MessageChannel;t=f.port1;var g=new MessageChannel;r=g.port1;n();m();window.parent.postMessage({type:"websocket_open",portOrdering:["control","data"],url:b,protocols:a||[],connectionId:I},e,[f.port2,g.port2])}())}var c=Reflect.construct(EventTarget,[],new.target);c.CONNECTING=0;c.OPEN=1;c.CLOSING=2;c.CLOSED=3;c.url=b;c.binaryType="arraybuffer";c.protocol="";c.extensions="";var l=0,t=null,r=null,q=[],F=new TextEncoder,
G=new TextDecoder;c.onopen=null;c.onmessage=null;c.onclose=null;c.onerror=null;Object.defineProperty(c,"readyState",{get:()=>l,enumerable:!0,configurable:!0});Object.defineProperty(c,"bufferedAmount",{get:()=>{var a=0;q.forEach(f=>{a+=typeof f==="string"?f.length:f.byteLength});return a},enumerable:!0,configurable:!0});var I=function(){var a;return((a=globalThis.crypto)==null?0:a.randomUUID)?globalThis.crypto.randomUUID():"xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx".replace(/[xy]/g,f=>{var g=Math.random()*
16|0;return(f==="x"?g:g&3|8).toString(16)})}();c.send=a=>{if(l===1)a instanceof Blob?a.arrayBuffer().then(f=>{k(f)}):k(a);else if(l===0)if(typeof a==="string")q.push(a);else if(a instanceof ArrayBuffer||ArrayBuffer.isView(a))q.push(h(a));else throw Error("Sending Blob is not supported before the connection is open.");else console.debug("WebSocket send called in CLOSING or CLOSED state; ignored.")};c.close=(a=1E3,f="")=>{if(l!==2&&l!==3){l=2;a={type:"close",code:a,reason:f,wasClean:a===1E3};var g;
(g=t)==null||g.postMessage(a)}};Promise.resolve().then(()=>p(d));return c}A(B,EventTarget);var C=document.currentScript,D=C==null?void 0:C.getAttribute("ws-interception-config");if(!D)throw Error("WebSocket Interceptor: Missing ws-interception-config attribute in the script tag.");var E=JSON.parse(D);if(!E.parentOrigin||typeof E.parentOrigin!=="string")throw Error("WebSocket Interceptor: Invalid parentOrigin in ws-interception-config");
(function(b){var d=Object.getOwnPropertyDescriptor(window,"WebSocket");if(!d||d.writable||d.configurable)d=Object.assign(function(e,h){try{let k=(new URL(e)).hostname;if(b.proxiedDomains.some(m=>k===m||k.endsWith(`.${m}`)))return new B(e,h,b.parentOrigin)}catch(k){throw window.parent.postMessage({type:"websocket_blocked",url:e,reason:"blocked_invalid_url"},b.parentOrigin),new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");}window.parent.postMessage({type:"websocket_blocked",
url:e,reason:"blocked_domain_not_allowlisted"},b.parentOrigin);throw new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");},{CONNECTING:0,OPEN:1,CLOSING:2,CLOSED:3}),Object.defineProperty(window,"WebSocket",{value:d,writable:!1,configurable:!1})})({proxiedDomains:E.proxiedDomains||[],parentOrigin:E.parentOrigin});}).call(this);
</script><script data-bard-client-injected="true">((function(modelInformation) {
  const originalFetch = window.fetch;
  // TODO: b/421908508 - Move these out of the script and match all generative AI model calls.
  let googleLlmBaseApiUrls = [
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':streamGenerateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageEditModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageTransformModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.ttsModelName + ':generateContent',
  ];
  modelInformation.deprecatedTextModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
    );
  });
  modelInformation.deprecatedImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predict',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predictLongRunning',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedGenerateImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedImageTransformModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });

  const pendingFetchResolvers = {};
  let nextPromiseId = 0;

  function handleStringInput(input, optionsArgument) {
    const actualUrl = input;
    const fetchCallArgs = [actualUrl, optionsArgument];
    const effectiveOptions = optionsArgument || {};
    const bodyForApiKeyCheck = effectiveOptions.body;
    const bodyForPostMessage = effectiveOptions.body;
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  function handleRequestInput(input, optionsArgument) {
    const actualUrl = input.url;
    const fetchCallArgs = [input, optionsArgument];
    const effectiveOptions = { method: input.method, headers: new Headers(input.headers) };
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (optionsArgument) {
      if (optionsArgument.method) effectiveOptions.method = optionsArgument.method;
      if (optionsArgument.headers) effectiveOptions.headers = new Headers(optionsArgument.headers);
      if ('body' in optionsArgument) {
        bodyForApiKeyCheck = optionsArgument.body;
        bodyForPostMessage = optionsArgument.body;
      } else {
        bodyForApiKeyCheck = undefined;
        bodyForPostMessage = input.body;
      }
    } else {
      bodyForApiKeyCheck = undefined;
      bodyForPostMessage = input.body;
    }
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  window.fetch = function(input, optionsArgument) {
    let actualUrl;
    let fetchCallArgs;
    let effectiveOptions = {};
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (typeof input === 'string') {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleStringInput(input, optionsArgument));
    } else if (input instanceof Request) {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleRequestInput(input, optionsArgument));
    } else {
      return originalFetch.apply(window, [input, optionsArgument]);
    }

    effectiveOptions.method = effectiveOptions.method || 'GET';
    if (!effectiveOptions.headers) {
      effectiveOptions.headers = new Headers();
    }


    if (typeof actualUrl === 'string' && googleLlmBaseApiUrls.some((url) => actualUrl.startsWith(url))) {
      let apiKeyIsNull = true;

      const regex = new RegExp("models/([^:]+)");
      const modelNameMatch = actualUrl.match(regex);
      const modelName = modelNameMatch ? modelNameMatch[1] : 'unspecified';


      try {
        const urlObject = new URL(actualUrl);  // Use URL object for robust parsing
        const apiKeyParam = urlObject.searchParams.get('key');
        if (apiKeyParam) {
          apiKeyIsNull = false;
        }
      } catch (e) {
        // Continue checks even if URL parsing fails
      }

      if (apiKeyIsNull && effectiveOptions.headers) {
        const h = new Headers(effectiveOptions.headers);
        const apiKeyHeaderValue = h.get('X-API-Key') || h.get('x-api-key');
        if (apiKeyHeaderValue) {
          apiKeyIsNull = false;
          return originalFetch.apply(window, fetchCallArgs);
        }
      }

      if (apiKeyIsNull && effectiveOptions.method && ['POST', 'PUT', 'PATCH'].includes(effectiveOptions.method.toUpperCase()) && typeof bodyForApiKeyCheck === 'string') {
        try {
          const bodyData = JSON.parse(bodyForApiKeyCheck);
          if (bodyData && bodyData.apiKey) {
            apiKeyIsNull = false;
            return originalFetch.apply(window, fetchCallArgs);
          }
        } catch (e) {
          // Ignore JSON parsing errors
        }
      }

      if(apiKeyIsNull) {
        const promiseId = nextPromiseId++;
        const promise = new Promise((resolve) => {
          pendingFetchResolvers[promiseId] = (resolvedResponse) => {
            delete pendingFetchResolvers[promiseId];
            resolve(resolvedResponse);
          };
        });

        let serializedBodyForPostMessage;
        if (typeof bodyForPostMessage === 'string' || bodyForPostMessage == null) {
            serializedBodyForPostMessage = bodyForPostMessage;
        } else if (bodyForPostMessage instanceof ReadableStream) {
            serializedBodyForPostMessage = null;
        } else {
            try {
                serializedBodyForPostMessage = JSON.stringify(bodyForPostMessage);
            } catch (e) {
                serializedBodyForPostMessage = null;
            }
        }

        const messageOptions = {
            method: effectiveOptions.method,
            headers: Object.fromEntries(new Headers(effectiveOptions.headers).entries()),
            body: serializedBodyForPostMessage
        };

        window.parent.postMessage({
          type: 'requestFetch',
          url: actualUrl,
          modelName: modelName,
          options: messageOptions,
          promiseId: promiseId,
        }, '*');

        return promise;
      }
      return originalFetch.apply(window, fetchCallArgs);
    }
    return originalFetch.apply(window, fetchCallArgs);
  };

  window.addEventListener('message', function(event) {
    if (event.data && event.data.type === 'resolveFetch') {
      const { promiseId, response } = event.data;
      if (pendingFetchResolvers[promiseId]) {
        try {
          const reconstructedResponse = new Response(response.body, {
            status: response.status,
            statusText: response.statusText,
            headers: new Headers(response.headers),
          });
          pendingFetchResolvers[promiseId](reconstructedResponse);
        } catch (error) {
          pendingFetchResolvers[promiseId](new Response(null, { status: 500, statusText: "Interceptor Response Reconstruction Error" }));
        }
      }
    }
  });

}))({"textModelName":"gemini-3-flash-preview","imageModelName":"imagen-4.0-generate-001","imageEditModelName":"gemini-3.1-flash-image","imageTransformModelName":"gemini-3-pro-image","videoModelName":"veo-2.0-generate-001","ttsModelName":"gemini-2.5-flash-preview-tts","deprecatedTextModelNames":["gemini-2.0-flash","gemini-2.5-flash","gemini-2.5-flash-preview-04-17","gemini-2.5-flash-preview-05-20","gemini-2.5-flash-preview-09-2025"],"deprecatedImageModelNames":["imagen-3.0-generate-001","imagen-3.0-generate-002"],"deprecatedGenerateImageModelNames":["gemini-2.5-flash-image-preview","gemini-2.5-flash-image","gemini-3.1-flash-image-preview"],"deprecatedImageTransformModelNames":["gemini-3-pro-image-preview-11-2025"]})</script><script data-bard-client-injected="true">(function() {
  const OVERLAY_SELECTOR =
    'dialog[open], [role="dialog"], [role="alertdialog"], [role="menu"], [role="listbox"], [role="combobox"]';

  function isVisibleOverlay(element) {
    if (element.closest('[hidden], [aria-hidden="true"], [inert]')) {
      return false;
    }
    if (window.getComputedStyle(element).visibility === 'hidden') {
      return false;
    }
    for (let cur = element; cur; cur = cur.parentElement) {
      if (window.getComputedStyle(cur).display === 'none') {
        return false;
      }
    }
    return true;
  }

  function hasOpenOverlay() {
    const candidates = document.querySelectorAll(OVERLAY_SELECTOR);
    for (let i = 0; i < candidates.length; i++) {
      if (isVisibleOverlay(candidates[i])) {
        return true;
      }
    }
    try {
      if (document.querySelector('[popover]:popover-open')) {
        return true;
      }
    } catch (e) {
      // Ignore engines that do not support :popover-open.
    }
    return false;
  }

  function isNonEmptySearchInput(target) {
    return (
      Boolean(target) &&
      target.tagName === 'INPUT' &&
      typeof target.type === 'string' &&
      target.type.toLowerCase() === 'search' &&
      typeof target.value === 'string' &&
      target.value.length > 0
    );
  }

  function shouldIgnoreEscape(event) {
    return (
      event.key !== 'Escape' ||
      event.altKey ||
      event.ctrlKey ||
      event.metaKey ||
      event.shiftKey ||
      event.isComposing ||
      event.repeat ||
      event.keyCode === 229 ||
      isNonEmptySearchInput(event.target)
    );
  }

  let shouldIgnoreCaptureState = false;

  window.addEventListener(
    'keydown',
    function(event) {
      if (event.key === 'Escape') {
        shouldIgnoreCaptureState =
          hasOpenOverlay() || isNonEmptySearchInput(event.target);
      }
    },
    {capture: true},
  );

  window.addEventListener('keydown', function(event) {
    if (
      shouldIgnoreEscape(event) ||
      event.defaultPrevented ||
      shouldIgnoreCaptureState
    ) {
      return;
    }
    const wasBlockedOnCapture = shouldIgnoreCaptureState;
    queueMicrotask(function() {
      if (event.defaultPrevented || wasBlockedOnCapture) {
        return;
      }
      if (window.parent && window.parent !== window) {
        window.parent.postMessage({'type': 'escapeKey'}, '*');
      }
    });
  });
})();</script><script data-bard-client-injected="true">(function() {
  function normalizeSlug(str) {
    try {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^p{L}p{N}s_-]/gu, '')
        .replace(/s+/g, '-');
    } catch (e) {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^a-z0-9s_-]/g, '')
        .replace(/s+/g, '-');
    }
  }

  function findTargetElement(hash) {
    if (!hash || hash === '#') {
      return null;
    }
    const rawId = hash.startsWith('#') ? hash.slice(1) : hash;
    let decodedId = rawId;
    try {
      decodedId = decodeURIComponent(rawId);
    } catch (e) {
      // Ignore URI malformed errors.
    }

    // 1. Direct ID match (raw and decoded).
    let target = document.getElementById(rawId) || document.getElementById(decodedId);
    if (target) {
      return target;
    }

    // 2. Name attribute match (<a name="...">).
    try {
      if (typeof CSS !== 'undefined' && CSS.escape) {
        target =
          document.querySelector('[name="' + CSS.escape(rawId) + '"]') ||
          document.querySelector('[name="' + CSS.escape(decodedId) + '"]');
      } else {
        const namedElements = document.getElementsByName(rawId);
        if (namedElements && namedElements.length > 0) {
          return namedElements[0];
        }
      }
    } catch (e) {
      // Ignore querySelector syntax errors.
    }
    if (target) {
      return target;
    }

    // 3. Match heading text by slug (for Markdown TOCs where headings lack explicit IDs).
    const targetSlug = normalizeSlug(decodedId);
    if (targetSlug) {
      for (const heading of document.querySelectorAll('h1, h2, h3, h4, h5, h6')) {
        if (normalizeSlug(heading.textContent || '') === targetSlug) {
          return heading;
        }
      }
    }

    return null;
  }

  document.addEventListener('click', function(event) {
    const target = event.target;
    const anchor = target && typeof target.closest === 'function' ? target.closest('a') : null;
    if (!anchor) {
      return;
    }

    const href = anchor.getAttribute('href');
    if (
      !href ||
      href.trim().toLowerCase().startsWith('javascript:') ||
      anchor.hasAttribute('download')
    ) {
      return;
    }

    // Check if the link is an in-page hash / anchor link.
    if (href.startsWith('#')) {
      event.preventDefault();
      const targetElement = findTargetElement(href);
      if (targetElement) {
        targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
      }
      return;
    }

    // Check if the URL has the same origin/pathname but with a hash.
    try {
      const url = new URL(anchor.href, window.location.href);
      if (
        url.hash &&
        url.origin === window.location.origin &&
        url.pathname === window.location.pathname
      ) {
        event.preventDefault();
        const targetElement = findTargetElement(url.hash);
        if (targetElement) {
          targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
        }
        return;
      }
    } catch (e) {
      // Fall through if URL parsing fails.
    }

    // For all external or full navigation links, prevent iframe-level navigation
    // (which breaks in AGSA WebView or sandboxed iframes) and ensure they open
    // safely in a new tab/window.
    if (anchor.target !== '_blank') {
      event.preventDefault();
      window.open(anchor.href, '_blank', 'noopener,noreferrer');
    }
  }, {capture: true});
})();</script><script data-bard-client-injected="true">(function(){'use strict';function a(){window.parent.postMessage({type:"interaction"},"*")}window.addEventListener("click",a,{capture:!0,passive:!0});window.addEventListener("touchstart",a,{capture:!0,passive:!0});window.addEventListener("keydown",a,{capture:!0,passive:!0});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const originalConsoleLog = console.log;
  const originalConsoleError = console.error;

    /**
   * Normalizes an error event or a promise rejection reason into a structured error object.
   * @param {*} errorEventOrReason The error object or reason.
   * @return {object} Structured error data { message, name, stack }.
   */
  function getErrorObject(errorEventOrReason) {
    if (errorEventOrReason instanceof Error) {
      return {
        message: errorEventOrReason.message,
        name: errorEventOrReason.name,
        stack: errorEventOrReason.stack,
      };
    }
    // Fallback for non-Error objects.
    try {
      return {
        message: JSON.stringify(errorEventOrReason),
        name: 'UnknownErrorType',
        stack: null,
      };
    } catch (e) {
      return {
        message: String(errorEventOrReason),
        name: 'UnknownErrorTypeNonStringifiable',
        stack: null,
      };
    }
  }

  /**
   * Converts an array of arguments (from log/error) into a single string.
   * Handles Error objects specially to include their message and stack.
   * @param {Array<*>} args - Arguments passed to console methods.
   * @return {string} A string representation of the arguments.
   */
  function stringifyArgs(args) {
    return args
      .map((arg) => {
        if (arg instanceof Error) {
          const {message, stack} = arg;
          return `Error: ${message}${stack ? ('\nStack: ' + stack) : ''}`;
        }
        if (typeof arg === 'object' && arg !== null) {
          try {
            return JSON.stringify(arg);
          } catch (error) {
            return '[Circular Object]';
          }
        } else {
          return String(arg);
        }
      })
      .join(' ');
  }

  console.log = function(...args) {
    const logString = stringifyArgs(args);
    window.parent.postMessage({ type: 'log', message: logString }, '*');
    originalConsoleLog.apply(console, args);
  };

  console.error = function(...args) {
    let errorData;
    if (args.length > 0 && args[0] instanceof Error) {
      const err = args[0];
      // If the first arg is an Error, capture its details.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        ...getErrorObject(err),
        rawArgsString: stringifyArgs(args.slice(1)),
        timestamp: new Date().toISOString(),
      };
    } else {
      // If not an Error object, treat all args as a general error message.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        message: stringifyArgs(args),
        name: 'ConsoleLoggedError',
        stack: null,
        timestamp: new Date().toISOString(),
      };
    }
    window.parent.postMessage(errorData, '*');
    originalConsoleError.apply(console, args);
  };

  // Listen for global unhandled synchronous errors.
  window.addEventListener('error', function(event) {
    const errorDetails = event.error ? getErrorObject(event.error) : {
      message: event.message,
      name: 'GlobalError',
      stack: null,
      filename: event.filename,
      lineno: event.lineno,
      colno: event.colno,
    };

    window.parent.postMessage({
      type: 'error',
      source: 'global',
      ...errorDetails,
      message: errorDetails.message || event.message,
      timestamp: new Date().toISOString(),
    }, '*');
  });

  // Listen for unhandled promise rejections (asynchronous errors).
  window.addEventListener('unhandledrejection', function(event) {
    const errorDetails = getErrorObject(event.reason);

    window.parent.postMessage({
      type: 'error',
      source: 'unhandledrejection',
      ...errorDetails,
      message: errorDetails.message || 'Unhandled Promise Rejection',
      timestamp: new Date().toISOString(),
    }, '*');
  });

})();</script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>EduNilai — Portal Nilai &amp; Hasil Belajar Murid</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js" crossorigin="anonymous"></script>
  <script src="https://apis.google.com/js/api.js"></script>
  <script src="https://accounts.google.com/gsi/client"></script><style id="googleidentityservice_button_styles">.qJTHM{-moz-user-select:none;-webkit-user-select:none;-ms-user-select:none;color:#202124;direction:ltr;-webkit-touch-callout:none;font-family:Roboto-Regular,arial,sans-serif;-webkit-font-smoothing:antialiased;font-weight:400;margin:0;overflow:hidden;-webkit-text-size-adjust:100%}.ynRLnc{left:-9999px;position:absolute;top:-9999px}.L6cTce{display:none}.bltWBb{overflow-wrap:break-word;word-break:break-word}.hSRGPd{color:#1a73e8;cursor:pointer;font-weight:500;text-decoration:none}.Bz112c-W3lGp{height:16px;width:16px}.Bz112c-E3DyYd{height:20px;width:20px}.Bz112c-r9oPif{height:24px;width:24px}.Bz112c-u2z5K{height:36px;width:36px}.Bz112c-uaxL4e{border-radius:10px}.LgbsSe-Bz112c{display:block}.S9gUrf-YoZ4jf{border:none;margin:0;padding:0}.S9gUrf-YoZ4jf *{border:none;margin:0;padding:0}.fFW7wc-ibnC6b>.aZ2wEe>div{border-color:#4285f4}.P1ekSe-ZMv3u{transition:height .2s linear}.P1ekSe-ZMv3u>div:first-child{background-color:#1a73e8!important;transition:width .3s linear}.P1ekSe-ZMv3u>div:nth-child(2){background-image:linear-gradient(90deg,rgba(255,255,255,.7),rgba(255,255,255,.7)),linear-gradient(90deg,#1a73e8,#1a73e8)!important}.P1ekSe-ZMv3u>div:nth-child(3){background-image:linear-gradient(90deg,rgba(255,255,255,.7),rgba(255,255,255,.7)),linear-gradient(90deg,#1a73e8,#1a73e8)!important}.haAclf{display:inline-block}.nsm7Bb-HzV7m-LgbsSe{border-radius:4px;box-sizing:border-box;transition:background-color .218s,border-color .218s;-moz-user-select:none;-webkit-user-select:none;-ms-user-select:none;-webkit-appearance:none;background-color:#fff;background-image:none;border:1px solid #dadce0;color:#3c4043;cursor:pointer;font-family:Google Sans,arial,sans-serif;font-size:.875rem;height:40px;letter-spacing:.25px;outline:none;overflow:hidden;padding:0 12px;position:relative;text-align:center;vertical-align:middle;white-space:nowrap;width:auto}.nsm7Bb-HzV7m-LgbsSe.TzA9Ye-LgbsSe{font-size:14px}@media screen and (-ms-high-contrast:active){.nsm7Bb-HzV7m-LgbsSe{border:2px solid windowText;color:windowText}}@media screen and (preferes-contrast:more){.nsm7Bb-HzV7m-LgbsSe{color:#000}}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe{font-size:.875rem;height:32px;letter-spacing:.25px;padding:0 10px}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe.TzA9Ye-LgbsSe{font-size:14px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe{font-size:.6875rem;height:20px;letter-spacing:.3px;padding:0 8px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe.TzA9Ye-LgbsSe{font-size:11px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe{padding:0;width:40px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe.pSzOP-SxQuSe{width:32px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe.purZT-SxQuSe{width:20px}.nsm7Bb-HzV7m-LgbsSe.JGcpL-RbRzK{border-radius:20px}.nsm7Bb-HzV7m-LgbsSe.JGcpL-RbRzK.pSzOP-SxQuSe{border-radius:16px}.nsm7Bb-HzV7m-LgbsSe.JGcpL-RbRzK.purZT-SxQuSe{border-radius:10px}.nsm7Bb-HzV7m-LgbsSe.i5vt6e-to915-Ia7Qfc{border:1px solid #8e918f;background-color:#131314;color:#e3e3e3}.nsm7Bb-HzV7m-LgbsSe.MFS4be-Ia7Qfc{border:none;color:#fff}.nsm7Bb-HzV7m-LgbsSe.MFS4be-v3pZbf-Ia7Qfc{background-color:#1a73e8}.nsm7Bb-HzV7m-LgbsSe.MFS4be-JaPV2b-Ia7Qfc{background-color:#202124;color:#e8eaed}@media screen and (prefers-contrast:more){.nsm7Bb-HzV7m-LgbsSe.MFS4be-JaPV2b-Ia7Qfc{color:#fff}}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{height:18px;margin-right:8px;min-width:18px;width:18px}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{height:14px;min-width:14px;width:14px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{height:10px;min-width:10px;width:10px}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-Bz112c{margin-left:8px;margin-right:-4px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{margin:0;padding:10px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe.pSzOP-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{padding:8px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe.purZT-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{padding:4px}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-top-left-radius:3px;border-bottom-left-radius:3px;display:flex;justify-content:center;align-items:center;background-color:#fff;height:36px;margin-left:-10px;margin-right:12px;min-width:36px;width:36px}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf .nsm7Bb-HzV7m-LgbsSe-Bz112c,.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf .nsm7Bb-HzV7m-LgbsSe-Bz112c{margin:0;padding:0}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{height:28px;margin-left:-8px;margin-right:10px;min-width:28px;width:28px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{height:16px;margin-left:-6px;margin-right:8px;min-width:16px;width:16px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:3px;margin-left:2px;margin-right:0;padding:0}.nsm7Bb-HzV7m-LgbsSe.JGcpL-RbRzK .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:18px}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe.JGcpL-RbRzK .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:14px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe.JGcpL-RbRzK .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:8px}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-bN97Pc-sM5MNb{display:flex;align-items:center;flex-direction:row;justify-content:space-between;flex-wrap:nowrap;height:100%;position:relative;width:100%}.nsm7Bb-HzV7m-LgbsSe .oXtfBe-l4eHX{justify-content:center}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-BPrWId{flex-grow:1;font-family:Google Sans,arial,sans-serif;font-weight:500;overflow:hidden;text-overflow:ellipsis;vertical-align:top}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe .nsm7Bb-HzV7m-LgbsSe-BPrWId{font-weight:300}.nsm7Bb-HzV7m-LgbsSe .oXtfBe-l4eHX .nsm7Bb-HzV7m-LgbsSe-BPrWId{flex-grow:0}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-MJoBVe{transition:background-color .218s;bottom:0;left:0;position:absolute;right:0;top:0}.nsm7Bb-HzV7m-LgbsSe:focus,.nsm7Bb-HzV7m-LgbsSe:hover{box-shadow:none;border-color:rgb(210,227,252);outline:none}.nsm7Bb-HzV7m-LgbsSe:focus-within{outline:2px solid #00639b;border-color:transparent}.nsm7Bb-HzV7m-LgbsSe:hover .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(66,133,244,.08)}.nsm7Bb-HzV7m-LgbsSe:active .nsm7Bb-HzV7m-LgbsSe-MJoBVe,.nsm7Bb-HzV7m-LgbsSe:focus .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(66,133,244,.1)}.nsm7Bb-HzV7m-LgbsSe.i5vt6e-to915-Ia7Qfc:hover .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(255,255,255,.08)}.nsm7Bb-HzV7m-LgbsSe.i5vt6e-to915-Ia7Qfc:active .nsm7Bb-HzV7m-LgbsSe-MJoBVe,.nsm7Bb-HzV7m-LgbsSe.i5vt6e-to915-Ia7Qfc:focus .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(255,255,255,.12)}.nsm7Bb-HzV7m-LgbsSe.MFS4be-Ia7Qfc:hover .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(255,255,255,.24)}.nsm7Bb-HzV7m-LgbsSe.MFS4be-Ia7Qfc:active .nsm7Bb-HzV7m-LgbsSe-MJoBVe,.nsm7Bb-HzV7m-LgbsSe.MFS4be-Ia7Qfc:focus .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(255,255,255,.32)}.nsm7Bb-HzV7m-LgbsSe .n1UuX-DkfjY{border-radius:50%;display:flex;height:20px;margin-left:-4px;margin-right:8px;min-width:20px;width:20px}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId{font-family:Roboto;font-size:12px;text-align:left}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff .fmcmS,.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .ssJRIf{overflow:hidden;text-overflow:ellipsis}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff{display:flex;align-items:center;color:#5f6368;fill:#5f6368;font-size:11px;font-weight:400}.nsm7Bb-HzV7m-LgbsSe.jVeSEe.i5vt6e-to915-Ia7Qfc .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff{color:#c4c7c5;fill:#c4c7c5}.nsm7Bb-HzV7m-LgbsSe.jVeSEe.MFS4be-Ia7Qfc .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff{color:#e8eaed;fill:#e8eaed}@media screen and (prefers-contrast:more){.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff,.nsm7Bb-HzV7m-LgbsSe.jVeSEe.MFS4be-Ia7Qfc .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff{color:#000;fill:#000}}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff .Bz112c{height:18px;margin:-3px -3px -3px 2px;min-width:18px;width:18px}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-top-left-radius:0;border-bottom-left-radius:0;border-top-right-radius:3px;border-bottom-right-radius:3px;margin-left:12px;margin-right:-10px}.nsm7Bb-HzV7m-LgbsSe.jVeSEe.JGcpL-RbRzK .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:18px}.L5Fo6c-sM5MNb{border:0;display:block;left:0;position:relative;top:0}.L5Fo6c-bF1uUb{border-radius:4px;bottom:0;cursor:pointer;left:0;position:absolute;right:0;top:0}.L5Fo6c-bF1uUb:focus{border:none;outline:none}sentinel{}</style>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }
    .table-scroll::-webkit-scrollbar {
      height: 8px;
      width: 8px;
    }
    .table-scroll::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    .table-scroll::-webkit-scrollbar-track {
      background: #f1f5f9;
      border-radius: 9999px;
    }
  </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.pointer-events-none{pointer-events:none}.pointer-events-auto{pointer-events:auto}.fixed{position:fixed}.sticky{position:sticky}.inset-0{inset:0px}.right-4{right:1rem}.top-0{top:0px}.top-4{top:1rem}.z-30{z-index:30}.z-50{z-index:50}.mx-auto{margin-left:auto;margin-right:auto}.mb-1{margin-bottom:0.25rem}.mb-1\.5{margin-bottom:0.375rem}.mb-3{margin-bottom:0.75rem}.mb-4{margin-bottom:1rem}.mb-5{margin-bottom:1.25rem}.mb-6{margin-bottom:1.5rem}.mt-0\.5{margin-top:0.125rem}.mt-1{margin-top:0.25rem}.mt-2{margin-top:0.5rem}.mt-5{margin-top:1.25rem}.mt-6{margin-top:1.5rem}.ml-1{margin-left:0.25rem}.mt-4{margin-top:1rem}.mr-1{margin-right:0.25rem}.block{display:block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-10{height:2.5rem}.h-12{height:3rem}.h-16{height:4rem}.h-2{height:0.5rem}.max-h-\[88vh\]{max-height:88vh}.min-h-screen{min-height:100vh}.w-10{width:2.5rem}.w-12{width:3rem}.w-2{width:0.5rem}.w-full{width:100%}.min-w-0{min-width:0px}.min-w-full{min-width:100%}.max-w-2xl{max-width:42rem}.max-w-3xl{max-width:48rem}.max-w-4xl{max-width:56rem}.max-w-7xl{max-width:80rem}.max-w-md{max-width:28rem}.max-w-sm{max-width:24rem}.flex-1{flex:1 1 0%}.shrink-0{flex-shrink:0}.translate-y-1{--tw-translate-y:0.25rem;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.cursor-pointer{cursor:pointer}.select-none{-webkit-user-select:none;user-select:none}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-end{align-items:flex-end}.items-center{align-items:center}.items-baseline{align-items:baseline}.items-stretch{align-items:stretch}.justify-end{justify-content:flex-end}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-1\.5{gap:0.375rem}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.gap-6{gap:1.5rem}.space-y-1 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.25rem * var(--tw-space-y-reverse))}.space-y-2 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.5rem * var(--tw-space-y-reverse))}.space-y-3 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.75rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.75rem * var(--tw-space-y-reverse))}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.space-y-6 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.5rem * var(--tw-space-y-reverse))}.divide-y > :not([hidden]) ~ :not([hidden]){--tw-divide-y-reverse:0;border-top-width:calc(1px * calc(1 - var(--tw-divide-y-reverse)));border-bottom-width:calc(1px * var(--tw-divide-y-reverse))}.divide-slate-100 > :not([hidden]) ~ :not([hidden]){--tw-divide-opacity:1;border-color:rgb(241 245 249 / var(--tw-divide-opacity, 1))}.divide-slate-200 > :not([hidden]) ~ :not([hidden]){--tw-divide-opacity:1;border-color:rgb(226 232 240 / var(--tw-divide-opacity, 1))}.self-start{align-self:flex-start}.overflow-auto{overflow:auto}.overflow-hidden{overflow:hidden}.overflow-x-auto{overflow-x:auto}.truncate{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.whitespace-nowrap{white-space:nowrap}.whitespace-pre{white-space:pre}.rounded-2xl{border-radius:1rem}.rounded-full{border-radius:9999px}.rounded-xl{border-radius:0.75rem}.rounded{border-radius:0.25rem}.rounded-lg{border-radius:0.5rem}.border{border-width:1px}.border-b{border-bottom-width:1px}.border-t{border-top-width:1px}.border-amber-300{--tw-border-opacity:1;border-color:rgb(252 211 77 / var(--tw-border-opacity, 1))}.border-emerald-200{--tw-border-opacity:1;border-color:rgb(167 243 208 / var(--tw-border-opacity, 1))}.border-indigo-100{--tw-border-opacity:1;border-color:rgb(224 231 255 / var(--tw-border-opacity, 1))}.border-indigo-200{--tw-border-opacity:1;border-color:rgb(199 210 254 / var(--tw-border-opacity, 1))}.border-indigo-200\/80{border-color:rgb(199 210 254 / 0.8)}.border-indigo-300{--tw-border-opacity:1;border-color:rgb(165 180 252 / var(--tw-border-opacity, 1))}.border-rose-200{--tw-border-opacity:1;border-color:rgb(254 205 211 / var(--tw-border-opacity, 1))}.border-slate-100{--tw-border-opacity:1;border-color:rgb(241 245 249 / var(--tw-border-opacity, 1))}.border-slate-200{--tw-border-opacity:1;border-color:rgb(226 232 240 / var(--tw-border-opacity, 1))}.border-slate-300{--tw-border-opacity:1;border-color:rgb(203 213 225 / var(--tw-border-opacity, 1))}.border-white\/15{border-color:rgb(255 255 255 / 0.15)}.border-emerald-300{--tw-border-opacity:1;border-color:rgb(110 231 183 / var(--tw-border-opacity, 1))}.border-emerald-700{--tw-border-opacity:1;border-color:rgb(4 120 87 / var(--tw-border-opacity, 1))}.border-sky-300{--tw-border-opacity:1;border-color:rgb(125 211 252 / var(--tw-border-opacity, 1))}.bg-slate-50{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.bg-amber-400{--tw-bg-opacity:1;background-color:rgb(251 191 36 / var(--tw-bg-opacity, 1))}.bg-amber-50{--tw-bg-opacity:1;background-color:rgb(255 251 235 / var(--tw-bg-opacity, 1))}.bg-emerald-50{--tw-bg-opacity:1;background-color:rgb(236 253 245 / var(--tw-bg-opacity, 1))}.bg-emerald-500{--tw-bg-opacity:1;background-color:rgb(16 185 129 / var(--tw-bg-opacity, 1))}.bg-emerald-600{--tw-bg-opacity:1;background-color:rgb(5 150 105 / var(--tw-bg-opacity, 1))}.bg-indigo-50{--tw-bg-opacity:1;background-color:rgb(238 242 255 / var(--tw-bg-opacity, 1))}.bg-indigo-50\/40{background-color:rgb(238 242 255 / 0.4)}.bg-indigo-50\/50{background-color:rgb(238 242 255 / 0.5)}.bg-indigo-50\/70{background-color:rgb(238 242 255 / 0.7)}.bg-indigo-600{--tw-bg-opacity:1;background-color:rgb(79 70 229 / var(--tw-bg-opacity, 1))}.bg-rose-100{--tw-bg-opacity:1;background-color:rgb(255 228 230 / var(--tw-bg-opacity, 1))}.bg-rose-50{--tw-bg-opacity:1;background-color:rgb(255 241 242 / var(--tw-bg-opacity, 1))}.bg-rose-600{--tw-bg-opacity:1;background-color:rgb(225 29 72 / var(--tw-bg-opacity, 1))}.bg-slate-100{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.bg-slate-900{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.bg-slate-900\/50{background-color:rgb(15 23 42 / 0.5)}.bg-slate-900\/60{background-color:rgb(15 23 42 / 0.6)}.bg-slate-950{--tw-bg-opacity:1;background-color:rgb(2 6 23 / var(--tw-bg-opacity, 1))}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-white\/10{background-color:rgb(255 255 255 / 0.1)}.bg-white\/15{background-color:rgb(255 255 255 / 0.15)}.bg-indigo-100{--tw-bg-opacity:1;background-color:rgb(224 231 255 / var(--tw-bg-opacity, 1))}.bg-indigo-50\/30{background-color:rgb(238 242 255 / 0.3)}.bg-sky-50{--tw-bg-opacity:1;background-color:rgb(240 249 255 / var(--tw-bg-opacity, 1))}.bg-sky-50\/30{background-color:rgb(240 249 255 / 0.3)}.bg-sky-600{--tw-bg-opacity:1;background-color:rgb(2 132 199 / var(--tw-bg-opacity, 1))}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.from-indigo-600{--tw-gradient-from:#4f46e5 var(--tw-gradient-from-position);--tw-gradient-to:rgb(79 70 229 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.via-indigo-700{--tw-gradient-to:rgb(67 56 202 / 0)  var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), #4338ca var(--tw-gradient-via-position), var(--tw-gradient-to)}.to-slate-900{--tw-gradient-to:#0f172a var(--tw-gradient-to-position)}.p-4{padding:1rem}.p-5{padding:1.25rem}.p-6{padding:1.5rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-3\.5{padding-left:0.875rem;padding-right:0.875rem}.px-4{padding-left:1rem;padding-right:1rem}.px-5{padding-left:1.25rem;padding-right:1.25rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-4{padding-top:1rem;padding-bottom:1rem}.py-6{padding-top:1.5rem;padding-bottom:1.5rem}.pt-1{padding-top:0.25rem}.pt-3{padding-top:0.75rem}.pt-4{padding-top:1rem}.pb-4{padding-bottom:1rem}.text-left{text-align:left}.text-center{text-align:center}.text-right{text-align:right}.font-mono{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace}.text-2xl{font-size:1.5rem;line-height:2rem}.text-base{font-size:1rem;line-height:1.5rem}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.text-3xl{font-size:1.875rem;line-height:2.25rem}.font-bold{font-weight:700}.font-extrabold{font-weight:800}.font-medium{font-weight:500}.font-semibold{font-weight:600}.uppercase{text-transform:uppercase}.leading-relaxed{line-height:1.625}.tracking-tight{letter-spacing:-0.025em}.tracking-wider{letter-spacing:0.05em}.text-slate-800{--tw-text-opacity:1;color:rgb(30 41 59 / var(--tw-text-opacity, 1))}.text-amber-900{--tw-text-opacity:1;color:rgb(120 53 15 / var(--tw-text-opacity, 1))}.text-emerald-700{--tw-text-opacity:1;color:rgb(4 120 87 / var(--tw-text-opacity, 1))}.text-indigo-100{--tw-text-opacity:1;color:rgb(224 231 255 / var(--tw-text-opacity, 1))}.text-indigo-100\/90{color:rgb(224 231 255 / 0.9)}.text-indigo-600{--tw-text-opacity:1;color:rgb(79 70 229 / var(--tw-text-opacity, 1))}.text-indigo-700{--tw-text-opacity:1;color:rgb(67 56 202 / var(--tw-text-opacity, 1))}.text-rose-700{--tw-text-opacity:1;color:rgb(190 18 60 / var(--tw-text-opacity, 1))}.text-rose-800{--tw-text-opacity:1;color:rgb(159 18 57 / var(--tw-text-opacity, 1))}.text-slate-100{--tw-text-opacity:1;color:rgb(241 245 249 / var(--tw-text-opacity, 1))}.text-slate-500{--tw-text-opacity:1;color:rgb(100 116 139 / var(--tw-text-opacity, 1))}.text-slate-600{--tw-text-opacity:1;color:rgb(71 85 105 / var(--tw-text-opacity, 1))}.text-slate-700{--tw-text-opacity:1;color:rgb(51 65 85 / var(--tw-text-opacity, 1))}.text-slate-900{--tw-text-opacity:1;color:rgb(15 23 42 / var(--tw-text-opacity, 1))}.text-slate-950{--tw-text-opacity:1;color:rgb(2 6 23 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-indigo-800{--tw-text-opacity:1;color:rgb(55 48 163 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.text-emerald-800{--tw-text-opacity:1;color:rgb(6 95 70 / var(--tw-text-opacity, 1))}.text-sky-700{--tw-text-opacity:1;color:rgb(3 105 161 / var(--tw-text-opacity, 1))}.text-sky-800{--tw-text-opacity:1;color:rgb(7 89 133 / var(--tw-text-opacity, 1))}.antialiased{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale}.opacity-0{opacity:0}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-md{--tw-shadow:0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 4px 6px -1px var(--tw-shadow-color), 0 2px 4px -2px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-sm{--tw-shadow:0 1px 2px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:0 1px 2px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-xl{--tw-shadow:0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 20px 25px -5px var(--tw-shadow-color), 0 8px 10px -6px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.transition{transition-property:color, background-color, border-color, fill, stroke, opacity, box-shadow, transform, filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.placeholder\:text-slate-400::placeholder{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.hover\:bg-amber-100:hover{--tw-bg-opacity:1;background-color:rgb(254 243 199 / var(--tw-bg-opacity, 1))}.hover\:bg-amber-300:hover{--tw-bg-opacity:1;background-color:rgb(252 211 77 / var(--tw-bg-opacity, 1))}.hover\:bg-emerald-700:hover{--tw-bg-opacity:1;background-color:rgb(4 120 87 / var(--tw-bg-opacity, 1))}.hover\:bg-indigo-100:hover{--tw-bg-opacity:1;background-color:rgb(224 231 255 / var(--tw-bg-opacity, 1))}.hover\:bg-indigo-700:hover{--tw-bg-opacity:1;background-color:rgb(67 56 202 / var(--tw-bg-opacity, 1))}.hover\:bg-rose-100:hover{--tw-bg-opacity:1;background-color:rgb(255 228 230 / var(--tw-bg-opacity, 1))}.hover\:bg-rose-700:hover{--tw-bg-opacity:1;background-color:rgb(190 18 60 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-100:hover{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-200:hover{--tw-bg-opacity:1;background-color:rgb(226 232 240 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-50:hover{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-800:hover{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-50\/80:hover{background-color:rgb(248 250 252 / 0.8)}.hover\:bg-emerald-100:hover{--tw-bg-opacity:1;background-color:rgb(209 250 229 / var(--tw-bg-opacity, 1))}.hover\:bg-sky-100:hover{--tw-bg-opacity:1;background-color:rgb(224 242 254 / var(--tw-bg-opacity, 1))}.hover\:bg-sky-700:hover{--tw-bg-opacity:1;background-color:rgb(3 105 161 / var(--tw-bg-opacity, 1))}.focus\:outline-none:focus{outline:2px solid transparent;outline-offset:2px}.focus\:ring-2:focus{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.focus\:ring-amber-300:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(252 211 77 / var(--tw-ring-opacity, 1))}.focus\:ring-indigo-500:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(99 102 241 / var(--tw-ring-opacity, 1))}.focus\:ring-sky-500:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(14 165 233 / var(--tw-ring-opacity, 1))}@media (min-width: 640px){.sm\:inline-flex{display:inline-flex}.sm\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.sm\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.sm\:grid-cols-4{grid-template-columns:repeat(4, minmax(0, 1fr))}.sm\:flex-row{flex-direction:row}.sm\:items-center{align-items:center}.sm\:justify-between{justify-content:space-between}.sm\:gap-2{gap:0.5rem}.sm\:self-auto{align-self:auto}.sm\:p-5{padding:1.25rem}.sm\:p-6{padding:1.5rem}.sm\:p-8{padding:2rem}.sm\:px-0{padding-left:0px;padding-right:0px}.sm\:px-6{padding-left:1.5rem;padding-right:1.5rem}.sm\:py-8{padding-top:2rem;padding-bottom:2rem}.sm\:text-3xl{font-size:1.875rem;line-height:2.25rem}.sm\:text-base{font-size:1rem;line-height:1.5rem}.sm\:text-lg{font-size:1.125rem;line-height:1.75rem}.sm\:text-sm{font-size:0.875rem;line-height:1.25rem}.sm\:text-2xl{font-size:1.5rem;line-height:2rem}}@media (min-width: 768px){.md\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.md\:flex-row{flex-direction:row}.md\:items-center{align-items:center}.md\:justify-between{justify-content:space-between}}@media (min-width: 1024px){.lg\:col-span-2{grid-column:span 2 / span 2}.lg\:w-96{width:24rem}.lg\:grid-cols-4{grid-template-columns:repeat(4, minmax(0, 1fr))}.lg\:grid-cols-6{grid-template-columns:repeat(6, minmax(0, 1fr))}.lg\:grid-cols-7{grid-template-columns:repeat(7, minmax(0, 1fr))}.lg\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.lg\:flex-row{flex-direction:row}.lg\:items-end{align-items:flex-end}.lg\:items-center{align-items:center}.lg\:justify-between{justify-content:space-between}.lg\:px-8{padding-left:2rem;padding-right:2rem}}</style></head>
<body class="bg-slate-50 text-slate-800 antialiased min-h-screen flex flex-col">
  <!-- Notifikasi Toast / Message Box -->
  <div id="toastContainer" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

  <!-- Modal Konfirmasi Kustom (Pengganti confirm()) -->
  <div id="confirmModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl shadow-xl border border-slate-200 max-w-md w-full p-6">
      <h3 id="confirmModalTitle" class="text-lg font-bold text-slate-900">Konfirmasi Tindakan</h3>
      <p id="confirmModalMessage" class="text-sm text-slate-600 mt-2 leading-relaxed"></p>
      <div class="mt-6 flex items-center justify-end gap-3">
        <button id="confirmCancelBtn" type="button" class="px-4 py-2.5 rounded-xl border border-slate-300 text-slate-700 text-sm font-semibold hover:bg-slate-50 transition">
          Batal
        </button>
        <button id="confirmOkBtn" type="button" class="px-4 py-2.5 rounded-xl bg-rose-600 text-white text-sm font-semibold hover:bg-rose-700 transition shadow-sm">
          Ya, Lanjutkan
        </button>
      </div>
    </div>
  </div>

  <!-- Modal Penampil Kode Sumber (index.html & Code.gs) -->
  <div id="sourceCodeModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 max-w-4xl w-full max-h-[88vh] flex flex-col overflow-hidden">
      <div class="px-5 py-4 border-b border-slate-200 flex items-center justify-between gap-3 bg-slate-50">
        <div class="min-w-0">
          <h3 id="sourceCodeModalTitle" class="text-base sm:text-lg font-bold text-slate-900 truncate">Kode Sumber — index.html</h3>
          <p id="sourceCodeModalSubtitle" class="text-xs text-slate-500 truncate">Salin seluruh kode HTML/JS aplikasi EduNilai saat ini.</p>
        </div>
        <div class="flex items-center gap-2 shrink-0">
          <button type="button" onclick="copyDisplayedSourceCode()" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition">
            Salin Kode
          </button>
          <button type="button" onclick="closeSourceCodeModal()" class="px-3.5 py-2 rounded-xl border border-slate-300 bg-white hover:bg-slate-100 text-slate-700 text-xs font-semibold transition">
            Tutup
          </button>
        </div>
      </div>
      <div class="flex-1 overflow-auto p-4 bg-slate-950 text-slate-100">
        <pre id="sourceCodeContent" class="text-xs leading-relaxed font-mono whitespace-pre overflow-x-auto"></pre>
      </div>
    </div>
  </div>

  <!-- Navbar Utama -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-2xs">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-10 h-10 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-extrabold text-lg shadow-sm shrink-0">
          EN
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-2">
            <span class="font-bold text-slate-900 text-base sm:text-lg truncate">EduNilai</span>
            <span id="cloudSyncBadge" class="hidden sm:inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-emerald-50 text-emerald-700 border border-emerald-200"><span class="w-2 h-2 rounded-full bg-emerald-500"></span>Database EduDrive Sekolah</span>
          </div>
          <p class="text-xs text-slate-500 truncate">Portal Nilai &amp; Hasil Belajar Murid</p>
        </div>
      </div>

      <!-- Navigasi Mode -->
      <nav class="flex items-center gap-1.5 sm:gap-2 shrink-0" aria-label="Navigasi Utama">
        <button id="navStudentBtn" type="button" onclick="switchView('student')" class="px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 bg-slate-100 text-slate-700 hover:bg-slate-200">
          <span>Portal Murid</span>
        </button>
        <button id="navTeacherBtn" type="button" onclick="switchView('teacher')" class="px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 bg-slate-100 text-slate-700 hover:bg-slate-200">
          <span>Panel Guru</span>
        </button>
        <button id="navAdminBtn" type="button" onclick="switchView('admin')" class="px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 bg-indigo-600 text-white shadow-xs">
          <span>Admin</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- Konten Utama -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">
    <!-- ==================== VIEW 1: PORTAL MURID ==================== -->
    <section id="studentView" class="space-y-6 hidden">
      <div class="bg-gradient-to-br from-indigo-600 via-indigo-700 to-slate-900 text-white rounded-2xl p-6 sm:p-8 shadow-md">
        <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">
          <div class="space-y-2 max-w-2xl">
            <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-semibold bg-white/15 text-indigo-100">
              Akses Terbuka Hasil Belajar
            </span>
            <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight">
              Portal Nilai &amp; Hasil Belajar Murid
            </h1>
            <p class="text-sm sm:text-base text-indigo-100/90 leading-relaxed">
              Pilih nama murid atau cari berdasarkan NISN untuk melihat rekap Nilai Harian (H1–H5), ASTSGs, ASASGs, nilai akhir, predikat, dan capaian tiap elemen pembelajaran.
            </p>
          </div>

          <div class="bg-white/10 backdrop-blur-xs border border-white/15 rounded-2xl p-4 sm:p-5 w-full lg:w-96 space-y-3">
            <div>
              <label for="studentSelect" class="block text-xs font-semibold uppercase tracking-wider text-indigo-100 mb-1.5">
                Pilih Murid
              </label>
              <select id="studentSelect" onchange="handleStudentSelectChange()" class="w-full rounded-xl bg-white text-slate-900 px-3.5 py-2.5 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-amber-300"><option value="stu-1" selected="">Aulia Rahmawati (2026001 • 5A)</option><option value="stu-2">Bima Pratama (2026002 • 5A)</option><option value="stu-3">Citra Kirana (2026003 • 5A)</option><option value="stu-4">Dimas Arya (2026004 • 5A)</option></select>
            </div>
            <div>
              <label for="studentNisnSearch" class="block text-xs font-semibold uppercase tracking-wider text-indigo-100 mb-1.5">
                Cari Cepat NISN / Nama
              </label>
              <div class="flex gap-2">
                <input id="studentNisnSearch" type="text" placeholder="Contoh: 2026001 atau Aulia" onkeydown="if(event.key==='Enter'){event.preventDefault();searchStudentByNisnOrName();}" class="flex-1 rounded-xl bg-white text-slate-900 px-3.5 py-2 text-sm placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-amber-300">
                <button type="button" onclick="searchStudentByNisnOrName()" class="px-3.5 py-2 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-semibold text-sm transition shrink-0">
                  Cari
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Ringkasan Profil & Nilai Murid -->
      <div id="studentReportContainer" class="space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
          <div class="lg:col-span-2 bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs">
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 pb-4 border-b border-slate-100">
              <div>
                <span class="text-xs font-semibold uppercase tracking-wider text-indigo-600">Identitas Murid</span>
                <h2 class="text-xl sm:text-2xl font-bold text-slate-900 mt-0.5">Aulia Rahmawati</h2>
              </div>
              <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-semibold bg-slate-100 text-slate-700 border border-slate-200 self-start sm:self-auto">
                NISN: <span class="font-mono ml-1">2026001</span>
              </span>
            </div>

            <dl class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-4 text-sm">
              <div>
                <dt class="text-xs font-semibold text-slate-400">Kelas</dt>
                <dd class="font-bold text-slate-800 mt-0.5">5A</dd>
              </div>
              <div>
                <dt class="text-xs font-semibold text-slate-400">Wali Kelas</dt>
                <dd class="font-bold text-slate-800 mt-0.5">Sari Wulandari, S.Pd.</dd>
              </div>
              <div>
                <dt class="text-xs font-semibold text-slate-400">Jenis Kelamin</dt>
                <dd class="font-bold text-slate-800 mt-0.5">Perempuan (P)</dd>
              </div>
            </dl>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs flex flex-col justify-between">
            <div>
              <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Rata-Rata Capaian</span>
              <div class="flex items-baseline gap-3 mt-2">
                <span class="text-3xl font-extrabold text-indigo-700">87.8</span>
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-100 text-indigo-800 border border-indigo-200">
                  B · Baik
                </span>
              </div>
            </div>
            <p class="text-xs text-slate-500 mt-4">
              Berdasarkan 2 elemen pembelajaran yang tercatat.
            </p>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex items-center justify-between gap-2">
            <div>
              <h3 class="text-lg font-bold text-slate-900">Rekap Nilai per Elemen Pembelajaran</h3>
              <p class="text-xs text-slate-500">Rincian Nilai Harian (H1–H5), penilaian tengah/akhir semester, nilai akhir, dan predikat.</p>
            </div>
          </div>

          <div class="table-scroll overflow-x-auto border border-slate-200 rounded-xl">
            <table class="min-w-full divide-y divide-slate-200 text-xs sm:text-sm">
              <thead class="bg-slate-50 text-slate-700 font-semibold">
                <tr>
                  <th class="px-4 py-3 text-left">Elemen Pembelajaran</th>
                  <th class="px-3 py-3 text-center">Semester</th>
                  <th class="px-2.5 py-3 text-center">H1</th>
                  <th class="px-2.5 py-3 text-center">H2</th>
                  <th class="px-2.5 py-3 text-center">H3</th>
                  <th class="px-2.5 py-3 text-center">H4</th>
                  <th class="px-2.5 py-3 text-center">H5</th>
                  <th class="px-3 py-3 text-center">ASTS</th>
                  <th class="px-3 py-3 text-center">ASAS</th>
                  <th class="px-3 py-3 text-center">Nilai Akhir</th>
                  <th class="px-3 py-3 text-center">Predikat</th>
                  <th class="px-4 py-3 text-left">Catatan</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100 bg-white">
                
                            <tr class="hover:bg-slate-50/80">
                              <td class="px-4 py-3 font-semibold text-slate-900">Bilangan &amp; Operasi Hitung</td>
                              <td class="px-3 py-3 text-center text-slate-600">Ganjil</td>
                              <td class="px-2.5 py-3 text-center font-mono">88.0</td>
                              <td class="px-2.5 py-3 text-center font-mono">90.0</td>
                              <td class="px-2.5 py-3 text-center font-mono">86.0</td>
                              <td class="px-2.5 py-3 text-center font-mono">92.0</td>
                              <td class="px-2.5 py-3 text-center font-mono">89.0</td>
                              <td class="px-3 py-3 text-center font-mono text-indigo-700" title="ASTSGs">90.0</td>
                              <td class="px-3 py-3 text-center font-mono text-indigo-700" title="ASASGs">91.0</td>
                              <td class="px-3 py-3 text-center font-extrabold text-slate-900">89.4</td>
                              <td class="px-3 py-3 text-center">
                                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-100 text-indigo-800 border border-indigo-200">
                                  B · Baik
                                </span>
                              </td>
                              <td class="px-4 py-3 text-slate-600">Sangat teliti dalam operasi hitung campuran.</td>
                            </tr>
                          
                            <tr class="hover:bg-slate-50/80">
                              <td class="px-4 py-3 font-semibold text-slate-900">Aljabar &amp; Pola Bilangan</td>
                              <td class="px-3 py-3 text-center text-slate-600">Ganjil</td>
                              <td class="px-2.5 py-3 text-center font-mono">85.0</td>
                              <td class="px-2.5 py-3 text-center font-mono">87.0</td>
                              <td class="px-2.5 py-3 text-center font-mono">88.0</td>
                              <td class="px-2.5 py-3 text-center font-mono">84.0</td>
                              <td class="px-2.5 py-3 text-center font-mono">86.0</td>
                              <td class="px-3 py-3 text-center font-mono text-indigo-700" title="ASTSGs">86.0</td>
                              <td class="px-3 py-3 text-center font-mono text-indigo-700" title="ASASGs">88.0</td>
                              <td class="px-3 py-3 text-center font-extrabold text-slate-900">86.3</td>
                              <td class="px-3 py-3 text-center">
                                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-100 text-indigo-800 border border-indigo-200">
                                  B · Baik
                                </span>
                              </td>
                              <td class="px-4 py-3 text-slate-600">Mampu menemukan pola bilangan dengan baik.</td>
                            </tr>
                          
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 2: LOGIN GURU & PANEL GURU ==================== -->
    <section id="teacherView" class="hidden space-y-6">
      <!-- Form Login Guru (Hanya Username & Kata Sandi) -->
      <div id="teacherLoginCard" class="max-w-md mx-auto bg-white rounded-2xl border border-slate-200 shadow-sm p-6 sm:p-8">
        <div class="text-center mb-6">
          <div class="w-12 h-12 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center mx-auto mb-3 font-bold text-xl">
            PG
          </div>
          <h2 class="text-xl font-bold text-slate-900">Login Panel Guru</h2>
          <p class="text-sm text-slate-500 mt-1">
            Masuk menggunakan akun guru untuk mengaktifkan elemen pembelajaran dan mengelola nilai murid.
          </p>
        </div>

        <form id="teacherLoginForm" onsubmit="handleTeacherLogin(event)" class="space-y-4">
          <div>
            <label for="teacherUsernameInput" class="block text-sm font-semibold text-slate-700 mb-1">
              Username Guru
            </label>
            <input id="teacherUsernameInput" type="text" required="" placeholder="Contoh: guru.sari" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
          </div>
          <div>
            <label for="teacherPasswordInput" class="block text-sm font-semibold text-slate-700 mb-1">
              Kata Sandi
            </label>
            <input id="teacherPasswordInput" type="password" required="" placeholder="Masukkan kata sandi" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
          </div>
          <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-sm transition shadow-xs">
            Masuk ke Panel Guru
          </button>
        </form>

        <div class="mt-5 pt-4 border-t border-slate-100 text-xs text-slate-500 space-y-1">
          <p class="font-semibold text-slate-600">Akun Contoh:</p>
          <p>Username: <span class="font-mono text-slate-700">guru.sari</span> • Sandi: <span class="font-mono text-slate-700">guru123</span></p>
          <p>Username: <span class="font-mono text-slate-700">guru.budi</span> • Sandi: <span class="font-mono text-slate-700">guru123</span></p>
        </div>
      </div>

      <!-- Workspace Panel Guru Setelah Login -->
      <div id="teacherWorkspace" class="hidden space-y-6">
        <!-- Header Guru & Elemen Pembelajaran Aktif -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
            <div>
              <div class="flex items-center gap-2 flex-wrap">
                <span class="px-2.5 py-1 rounded-full text-xs font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200">
                  Guru Aktif
                </span>
                <span id="teacherActiveNameBadge" class="text-lg font-bold text-slate-900">-</span>
              </div>
              <p id="teacherActiveMetaText" class="text-xs sm:text-sm text-slate-500 mt-1"></p>
            </div>
            <button type="button" onclick="handleTeacherLogout()" class="px-4 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-slate-700 text-sm font-semibold transition self-start sm:self-auto">
              Keluar
            </button>
          </div>

          <!-- Bar Elemen Pembelajaran Aktif -->
          <div class="bg-indigo-50/70 border border-indigo-200/80 rounded-2xl p-4 space-y-3">
            <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
              <div>
                <span class="text-xs font-semibold uppercase tracking-wider text-indigo-700">Elemen Pembelajaran Aktif</span>
                <p id="activeElementDisplay" class="text-base font-bold text-slate-900 mt-0.5">-</p>
              </div>
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-2">
                <select id="activeElementSelect" onchange="setActiveLearningElement(this.value)" class="rounded-xl border border-indigo-200 bg-white px-3 py-2 text-sm font-medium text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500"></select>
                <button type="button" onclick="syncActiveElementToInputs()" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-semibold transition shrink-0">
                  Terapkan ke Form &amp; Filter
                </button>
              </div>
            </div>
            <div id="activeElementChips" class="flex flex-wrap gap-2"></div>
          </div>
        </div>

        <!-- Statistik Ringkas Guru -->
        <div id="teacherStatsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-4"></div>

        <!-- Form Input / Edit Nilai -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
            <div>
              <h3 id="gradeFormTitle" class="text-lg font-bold text-slate-900">Input Nilai Murid</h3>
              <p class="text-xs text-slate-500 mt-0.5">
                Isi Nilai Harian 1–5 serta ASTSGs dan ASASGs (rentang 0–100). Nilai akhir dihitung otomatis.
              </p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button id="toggleClassGradeViewBtn" type="button" onclick="toggleClassGradeInputPanel()" class="px-3.5 py-1.5 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 text-xs font-semibold transition">
                Input Nilai Tiap Kelas
              </button>
              <button type="button" onclick="resetGradeForm()" class="px-3.5 py-1.5 rounded-xl border border-slate-200 hover:bg-slate-50 text-xs font-semibold text-slate-600 transition">
                Reset Form
              </button>
            </div>
          </div>

          <!-- Penampil Input Nilai Tiap Kelas -->
          <div id="classGradeInputPanel" class="hidden mb-5 rounded-2xl border border-indigo-200 bg-indigo-50/50 p-4 space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div>
                <h4 class="text-sm font-bold text-slate-900">Penampil Input Nilai Tiap Kelas</h4>
                <p id="classGradePanelSubtitle" class="text-xs text-slate-600 mt-0.5">
                  Pilih kelas untuk menampilkan daftar murid dan mengisi nilai secara langsung per kelas.
                </p>
              </div>
              <div class="flex flex-wrap items-center gap-2">
                <select id="classGradeSelect" onchange="handleClassGradeSelectChange(this.value)" class="rounded-xl border border-indigo-200 bg-white px-3 py-1.5 text-xs sm:text-sm font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500"></select>
                <button type="button" onclick="saveAllClassGrades()" class="px-3.5 py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition shadow-2xs">
                  Simpan Semua Nilai Kelas
                </button>
              </div>
            </div>

            <div id="classGradeQuickButtons" class="flex flex-wrap gap-2"></div>

            <div class="table-scroll overflow-x-auto border border-indigo-200/80 rounded-xl bg-white">
              <table class="min-w-full divide-y divide-slate-200 text-xs sm:text-sm">
                <thead class="bg-slate-50 text-slate-700 font-semibold">
                  <tr>
                    <th class="px-3 py-2.5 text-left">Murid</th>
                    <th class="px-2 py-2.5 text-center">H1</th>
                    <th class="px-2 py-2.5 text-center">H2</th>
                    <th class="px-2 py-2.5 text-center">H3</th>
                    <th class="px-2 py-2.5 text-center">H4</th>
                    <th class="px-2 py-2.5 text-center">H5</th>
                    <th class="px-2 py-2.5 text-center">ASTS</th>
                    <th class="px-2 py-2.5 text-center">ASAS</th>
                    <th class="px-3 py-2.5 text-center">Akhir</th>
                    <th class="px-3 py-2.5 text-right">Aksi</th>
                  </tr>
                </thead>
                <tbody id="classGradeInputTableBody" class="divide-y divide-slate-100 bg-white"></tbody>
              </table>
            </div>
          </div>

          <form id="gradeForm" onsubmit="handleGradeFormSubmit(event)" class="space-y-4">
            <input type="hidden" id="editingGradeId" value="">

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
              <div>
                <label for="gradeStudentSelect" class="block text-xs font-semibold text-slate-700 mb-1">
                  Murid
                </label>
                <select id="gradeStudentSelect" required="" onchange="handleGradeStudentChange()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"></select>
              </div>

              <div>
                <label for="gradeElementInput" class="block text-xs font-semibold text-slate-700 mb-1">
                  Elemen Pembelajaran
                </label>
                <input id="gradeElementInput" type="text" required="" list="learningElementSuggestions" placeholder="Contoh: Bilangan &amp; Operasi Hitung" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                <datalist id="learningElementSuggestions"></datalist>
              </div>

              <div>
                <label for="gradeSemesterSelect" class="block text-xs font-semibold text-slate-700 mb-1">
                  Semester
                </label>
                <select id="gradeSemesterSelect" onchange="updateLiveGradeCalculator()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                  <option value="Ganjil">Ganjil</option>
                  <option value="Genap">Genap</option>
                </select>
              </div>

              <div>
                <label for="gradeNoteInput" class="block text-xs font-semibold text-slate-700 mb-1">
                  Catatan Capaian (Opsional)
                </label>
                <input id="gradeNoteInput" type="text" placeholder="Catatan singkat perkembangan murid" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
              </div>
            </div>

            <!-- Nilai Harian 1-5 + ASTSGs + ASASGs -->
            <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-7 gap-3 pt-1">
              <div>
                <label for="gradeDaily1Input" class="block text-xs font-semibold text-slate-700 mb-1">Harian 1</label>
                <input id="gradeDaily1Input" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
              </div>
              <div>
                <label for="gradeDaily2Input" class="block text-xs font-semibold text-slate-700 mb-1">Harian 2</label>
                <input id="gradeDaily2Input" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
              </div>
              <div>
                <label for="gradeDaily3Input" class="block text-xs font-semibold text-slate-700 mb-1">Harian 3</label>
                <input id="gradeDaily3Input" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
              </div>
              <div>
                <label for="gradeDaily4Input" class="block text-xs font-semibold text-slate-700 mb-1">Harian 4</label>
                <input id="gradeDaily4Input" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
              </div>
              <div>
                <label for="gradeDaily5Input" class="block text-xs font-semibold text-slate-700 mb-1">Harian 5</label>
                <input id="gradeDaily5Input" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
              </div>
              <div>
                <label for="gradeAstsgsInput" class="block text-xs font-semibold text-indigo-700 mb-1">ASTSGs</label>
                <input id="gradeAstsgsInput" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-indigo-300 bg-indigo-50/40 px-3 py-2 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500">
              </div>
              <div>
                <label for="gradeAsasgsInput" class="block text-xs font-semibold text-indigo-700 mb-1">ASASGs</label>
                <input id="gradeAsasgsInput" type="number" min="0" max="100" step="0.1" value="0" oninput="updateLiveGradeCalculator()" class="w-full rounded-xl border border-indigo-300 bg-indigo-50/40 px-3 py-2 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500">
              </div>
            </div>

            <!-- Kalkulator Nilai Akhir Langsung & Tombol Simpan -->
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 pt-3 border-t border-slate-100">
              <div class="flex items-center gap-3 flex-wrap">
                <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Nilai Akhir:</span>
                <span id="liveFinalScorePreview" class="text-xl font-extrabold text-indigo-700">0.0</span>
                <span id="livePredicatePreview" class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold bg-rose-100 text-rose-800 border border-rose-200">
                  D · Perlu Bimbingan
                </span>
              </div>

              <div class="flex items-center gap-2.5">
                <button type="submit" class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold transition shadow-xs">
                  Simpan Nilai
                </button>
              </div>
            </div>
          </form>
        </div>

        <!-- Impor / Ekspor Nilai Excel & CSV -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
            <div>
              <h3 class="text-base font-bold text-slate-900">Impor &amp; Ekspor Data Nilai (Excel / CSV)</h3>
              <p id="gradesExcelHintText" class="text-xs text-slate-500 mt-0.5">
                Kolom didukung: NISN / Nama Murid, Elemen Pembelajaran, Semester, Harian 1–5, ASTSGs, ASASGs, Catatan.
              </p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button type="button" onclick="downloadGradesTemplate()" class="px-3.5 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-700 transition">
                Unduh Template
              </button>
              <button type="button" onclick="exportFilteredGradesToExcel()" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition">
                Ekspor Nilai (.xlsx)
              </button>
              <label class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition cursor-pointer">
                <span>Impor File Nilai</span>
                <input id="gradesExcelFileInput" type="file" accept=".xlsx,.xls,.csv" onchange="handleGradesExcelFileSelect(event)" class="hidden">
              </label>
            </div>
          </div>

          <div id="gradesImportPreviewContainer" class="hidden border border-indigo-100 bg-indigo-50/40 rounded-xl p-4 space-y-3"></div>
        </div>

        <!-- Filter & Tabel Rekap Nilai Guru -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-3">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 flex-1">
              <div>
                <label for="filterTeacherSearch" class="block text-xs font-semibold text-slate-600 mb-1">Cari Murid / NISN</label>
                <input id="filterTeacherSearch" type="text" placeholder="Ketik nama atau NISN..." oninput="renderTeacherGradesTable()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
              </div>
              <div>
                <label for="filterTeacherElement" class="block text-xs font-semibold text-slate-600 mb-1">Elemen Pembelajaran</label>
                <select id="filterTeacherElement" onchange="renderTeacherGradesTable()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"></select>
              </div>
              <div>
                <label for="filterTeacherSemester" class="block text-xs font-semibold text-slate-600 mb-1">Semester</label>
                <select id="filterTeacherSemester" onchange="updateLiveGradeCalculator(); renderTeacherGradesTable();" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                  <option value="ALL">Semua Semester</option>
                  <option value="Ganjil">Ganjil</option>
                  <option value="Genap">Genap</option>
                </select>
              </div>
              <div class="flex items-end">
                <button type="button" onclick="resetTeacherFilters()" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-700 transition">
                  Reset Filter
                </button>
              </div>
            </div>
          </div>

          <div class="table-scroll overflow-x-auto border border-slate-200 rounded-xl">
            <table class="min-w-full divide-y divide-slate-200 text-xs sm:text-sm">
              <thead class="bg-slate-50 text-slate-700 font-semibold">
                <tr>
                  <th class="px-3 py-3 text-left">Murid</th>
                  <th class="px-3 py-3 text-left">Elemen Pembelajaran</th>
                  <th class="px-3 py-3 text-center">Sem</th>
                  <th class="px-2.5 py-3 text-center">H1</th>
                  <th class="px-2.5 py-3 text-center">H2</th>
                  <th class="px-2.5 py-3 text-center">H3</th>
                  <th class="px-2.5 py-3 text-center">H4</th>
                  <th class="px-2.5 py-3 text-center">H5</th>
                  <th id="teacherHeaderAsts" class="px-2.5 py-3 text-center">ASTSGs</th>
                  <th id="teacherHeaderAsas" class="px-2.5 py-3 text-center">ASASGs</th>
                  <th class="px-3 py-3 text-center">Nilai Akhir</th>
                  <th class="px-3 py-3 text-center">Predikat</th>
                  <th class="px-3 py-3 text-right">Aksi</th>
                </tr>
              </thead>
              <tbody id="teacherGradesTableBody" class="divide-y divide-slate-100 bg-white"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 3: LOGIN & PANEL ADMIN ==================== -->
    <section id="adminView" class="space-y-6">
      <!-- Login Admin -->
      <div id="adminLoginCard" class="max-w-md mx-auto bg-white rounded-2xl border border-slate-200 shadow-sm p-6 sm:p-8 hidden">
        <div class="text-center mb-6">
          <div class="w-12 h-12 rounded-2xl bg-slate-900 text-white flex items-center justify-center mx-auto mb-3 font-bold text-xl">
            AD
          </div>
          <h2 class="text-xl font-bold text-slate-900">Login Administrator</h2>
          <p class="text-sm text-slate-500 mt-1">
            Kelola data murid, akun guru, impor/ekspor massal, backup, dan database Google Drive.
          </p>
        </div>

        <form id="adminLoginForm" onsubmit="handleAdminLogin(event)" class="space-y-4">
          <div>
            <label for="adminUsernameInput" class="block text-sm font-semibold text-slate-700 mb-1">
              Username Admin
            </label>
            <input id="adminUsernameInput" type="text" required="" placeholder="admin" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
          </div>
          <div>
            <label for="adminPasswordInput" class="block text-sm font-semibold text-slate-700 mb-1">
              Kata Sandi Admin
            </label>
            <input id="adminPasswordInput" type="password" required="" placeholder="admin123" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
          </div>
          <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition">
            Masuk ke Panel Admin
          </button>
        </form>
      </div>

      <!-- Workspace Panel Admin -->
      <div id="adminWorkspace" class="space-y-6">
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
          <div>
            <h2 class="text-xl font-bold text-slate-900">Panel Administrasi Sekolah</h2>
            <p id="adminLastSyncText" class="text-xs text-slate-500 mt-0.5">Pembaruan terakhir: 07 Des 2026, 13.59 • Sinkron Drive: Belum pernah</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button type="button" onclick="openSourceCodeModal('html')" class="px-3.5 py-2 rounded-xl border border-indigo-200 bg-indigo-50/70 hover:bg-indigo-100 text-xs font-semibold text-indigo-700 transition">
              Lihat Kode index.html
            </button>
            <button type="button" onclick="openSourceCodeModal('gs')" class="px-3.5 py-2 rounded-xl border border-amber-300 bg-amber-50 hover:bg-amber-100 text-xs font-semibold text-amber-900 transition">
              Lihat Kode Code.gs
            </button>
            <button type="button" onclick="exportDatabaseToExcel()" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition">
              Ekspor Database (.xlsx)
            </button>
            <button type="button" onclick="exportFullBackupJson()" class="px-3.5 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-700 transition">
              Backup JSON
            </button>
            <button type="button" onclick="confirmResetSampleData()" class="px-3.5 py-2 rounded-xl border border-rose-200 bg-rose-50 hover:bg-rose-100 text-xs font-semibold text-rose-700 transition">
              Reset Data Contoh
            </button>
            <button type="button" onclick="handleAdminLogout()" class="px-3.5 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold transition">
              Keluar Admin
            </button>
          </div>
        </div>

        <!-- Statistik Admin -->
        <div id="adminStatsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Jumlah Murid</p>
          <p class="text-2xl font-extrabold text-slate-900 mt-1">4</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Jumlah Guru</p>
          <p class="text-2xl font-extrabold text-indigo-700 mt-1">2</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Total Entri Nilai</p>
          <p class="text-2xl font-extrabold text-slate-900 mt-1">4</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Status Google Drive</p>
          <p class="text-sm font-bold text-emerald-700 mt-2 truncate">Belum Terhubung</p>
        </div>
      </div>

        <!-- Database Google Drive -->
        <div id="googleDrivePanelContainer" class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <h3 class="text-lg font-bold text-slate-900">Database Google Drive &amp; Koneksi Antar Perangkat</h3>
              <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200">
                Database EduDrive Sekolah
              </span>
              <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">Apps Script Aktif</span>
            </div>
            <p class="text-xs text-slate-500 mt-0.5">
              Terhubung ke <strong>Database EduDrive Sekolah</strong> di Google Drive via Google Apps Script atau Google Drive API serta sinkronisasi antar perangkat.
            </p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button type="button" onclick="testAppsScriptConnection()" class="px-3.5 py-2 rounded-xl border border-indigo-200 bg-indigo-50/70 hover:bg-indigo-100 text-xs font-semibold text-indigo-700 transition">
              Tes Script
            </button>
            <button type="button" onclick="createFreeGoogleDriveDatabase()" class="px-3.5 py-2 rounded-xl border border-emerald-300 bg-emerald-50 hover:bg-emerald-100 text-xs font-semibold text-emerald-800 transition">
              Buat Database Gratis
            </button>
            <button type="button" onclick="createNewGoogleDriveDatabase()" class="px-3.5 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-700 transition">
              Buat Baru di Drive
            </button>
            <button type="button" onclick="syncDatabaseWithGoogleDrive()" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-xs font-semibold text-white transition">
              Sinkronkan Database
            </button>
            <button type="button" onclick="joinDeviceRoomAndSync()" class="px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-xs font-semibold text-white transition">
              Hubungkan Perangkat
            </button>
            <button type="button" onclick="copyDeviceInviteLink()" class="px-3.5 py-2 rounded-xl border border-sky-300 bg-sky-50 hover:bg-sky-100 text-xs font-semibold text-sky-800 transition">
              Salin Tautan Perangkat
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-6 gap-3 pt-1">
          <div>
            <label for="gdriveSyncRoomCodeInput" class="block text-xs font-semibold text-sky-700 mb-1">Kode Ruang Antar Perangkat</label>
            <input id="gdriveSyncRoomCodeInput" type="text" value="edudrive-sekolah-utama" onchange="updateGoogleDriveConfigFromInputs()" placeholder="edudrive-sekolah-utama" class="w-full rounded-xl border border-sky-300 bg-sky-50/30 px-3 py-2 text-xs sm:text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-sky-500">
          </div>
          <div>
            <label for="gdriveDeploymentIdInput" class="block text-xs font-semibold text-indigo-700 mb-1">Deployment ID (Apps Script)</label>
            <input id="gdriveDeploymentIdInput" type="text" value="AKfycbx8_nAEZqPBw35DdfZwW_aKp-xoY7yf3F3Hi0HUI5pIE_KKUcB0FJ-2U1BJUs_NCVRDxA" onchange="handleDeploymentIdInputChange()" onkeydown="if(event.key==='Enter'){event.preventDefault();handleDeploymentIdInputChange();}" placeholder="AKfycbx..." class="w-full rounded-xl border border-indigo-300 bg-indigo-50/30 px-3 py-2 text-xs sm:text-sm font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500">
          </div>
          <div class="lg:col-span-2">
            <label for="gdriveAppsScriptUrlInput" class="block text-xs font-semibold text-indigo-700 mb-1">URL Google Apps Script (Web App)</label>
            <div class="flex gap-2">
              <input id="gdriveAppsScriptUrlInput" type="url" value="https://script.google.com/macros/s/AKfycbx8_nAEZqPBw35DdfZwW_aKp-xoY7yf3F3Hi0HUI5pIE_KKUcB0FJ-2U1BJUs_NCVRDxA/exec" onchange="handleAppsScriptUrlInputChange()" onkeydown="if(event.key==='Enter'){event.preventDefault();saveAppsScriptUrl();}" placeholder="https://script.google.com/macros/s/.../exec" class="flex-1 min-w-0 rounded-xl border border-indigo-300 bg-indigo-50/30 px-3 py-2 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <button type="button" onclick="saveAppsScriptUrl()" class="px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition shrink-0">
                Simpan URL
              </button>
            </div>
          </div>
          <div>
            <label for="gdriveDatabaseNameInput" class="block text-xs font-semibold text-slate-600 mb-1">Nama Database Sekolah</label>
            <input id="gdriveDatabaseNameInput" type="text" value="Database EduDrive Sekolah" onchange="updateGoogleDriveConfigFromInputs()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-xs sm:text-sm font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500">
          </div>
          <div>
            <label for="gdriveFileNameInput" class="block text-xs font-semibold text-slate-600 mb-1">Nama File di Google Drive</label>
            <input id="gdriveFileNameInput" type="text" value="database-edudrive-sekolah.json" onchange="updateGoogleDriveConfigFromInputs()" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
          </div>
        </div>

        <div class="text-xs text-slate-500">
          Deployment ID: <span class="font-mono font-semibold text-indigo-700">AKfycbx8_nAEZqPBw35DdfZwW_aKp-xoY7yf3F3Hi0HUI5pIE_KKUcB0FJ-2U1BJUs_NCVRDxA</span> •
          Ruang Perangkat: <strong class="text-sky-700">edudrive-sekolah-utama</strong>
        </div>

        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs text-slate-500 pt-1">
          <label class="inline-flex items-center gap-2 cursor-pointer select-none">
            <input id="gdriveAutoSyncCheckbox" type="checkbox" checked="" onchange="updateGoogleDriveConfigFromInputs()" class="rounded border-slate-300 text-indigo-600 focus:ring-indigo-500">
            <span>Sinkronisasi otomatis ke Database EduDrive Sekolah saat ada perubahan nilai, murid, atau guru</span>
          </label>
          <span>
            Database: <strong class="text-slate-700">Database EduDrive Sekolah</strong> •
            File ID: <span class="font-mono text-slate-700">Belum dibuat</span> •
            Sinkron terakhir: <span class="font-semibold text-slate-700">Belum pernah</span>
          </span>
        </div>
      </div>

        <!-- Kelola Data Murid -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
            <div>
              <h3 class="text-lg font-bold text-slate-900">Data Murid</h3>
              <p class="text-xs text-slate-500">Tambah, ubah, hapus, atau impor/ekspor data murid.</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button type="button" onclick="exportStudentsToExcel()" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition">
                Ekspor Murid (.xlsx)
              </button>
              <label class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition cursor-pointer">
                <span>Impor Murid</span>
                <input id="studentsExcelFileInput" type="file" accept=".xlsx,.xls,.csv" onchange="handleStudentsExcelFileSelect(event)" class="hidden">
              </label>
            </div>
          </div>

          <form id="studentForm" onsubmit="handleStudentFormSubmit(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-3">
            <input type="hidden" id="editingStudentId" value="">
            <input id="studentNisnInput" type="text" required="" placeholder="NISN" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <input id="studentNameInput" type="text" required="" placeholder="Nama Lengkap Murid" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <input id="studentClassInput" type="text" required="" placeholder="Kelas (Contoh: 5A)" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <input id="studentHomeroomInput" type="text" placeholder="Wali Kelas (Contoh: Sari Wulandari, S.Pd.)" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <select id="studentGenderInput" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <option value="L">Laki-laki (L)</option>
              <option value="P">Perempuan (P)</option>
            </select>
            <div class="flex items-center gap-2">
              <button type="submit" class="flex-1 px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold transition">
                Simpan Murid
              </button>
              <button type="button" onclick="resetStudentForm()" class="px-3 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-600 transition">
                Batal
              </button>
            </div>
          </form>

          <div class="table-scroll overflow-x-auto border border-slate-200 rounded-xl">
            <table class="min-w-full divide-y divide-slate-200 text-xs sm:text-sm">
              <thead class="bg-slate-50 text-slate-700 font-semibold">
                <tr>
                  <th class="px-4 py-3 text-left">NISN</th>
                  <th class="px-4 py-3 text-left">Nama Murid</th>
                  <th class="px-4 py-3 text-center">Kelas</th>
                  <th class="px-4 py-3 text-left">Wali Kelas</th>
                  <th class="px-4 py-3 text-center">L/P</th>
                  <th class="px-4 py-3 text-right">Aksi</th>
                </tr>
              </thead>
              <tbody id="adminStudentsTableBody" class="divide-y divide-slate-100 bg-white">
            <tr class="hover:bg-slate-50/80">
              <td class="px-4 py-3 font-mono text-slate-700">2026001</td>
              <td class="px-4 py-3 font-semibold text-slate-900">Aulia Rahmawati</td>
              <td class="px-4 py-3 text-center text-slate-700">5A</td>
              <td class="px-4 py-3 text-left text-slate-600">Sari Wulandari, S.Pd.</td>
              <td class="px-4 py-3 text-center text-slate-600">P</td>
              <td class="px-4 py-3 text-right whitespace-nowrap">
                <button type="button" onclick="editStudentRecord('stu-1')" class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold mr-1">Edit</button>
                <button type="button" onclick="deleteStudentRecord('stu-1')" class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold">Hapus</button>
              </td>
            </tr>
          
            <tr class="hover:bg-slate-50/80">
              <td class="px-4 py-3 font-mono text-slate-700">2026002</td>
              <td class="px-4 py-3 font-semibold text-slate-900">Bima Pratama</td>
              <td class="px-4 py-3 text-center text-slate-700">5A</td>
              <td class="px-4 py-3 text-left text-slate-600">Sari Wulandari, S.Pd.</td>
              <td class="px-4 py-3 text-center text-slate-600">L</td>
              <td class="px-4 py-3 text-right whitespace-nowrap">
                <button type="button" onclick="editStudentRecord('stu-2')" class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold mr-1">Edit</button>
                <button type="button" onclick="deleteStudentRecord('stu-2')" class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold">Hapus</button>
              </td>
            </tr>
          
            <tr class="hover:bg-slate-50/80">
              <td class="px-4 py-3 font-mono text-slate-700">2026003</td>
              <td class="px-4 py-3 font-semibold text-slate-900">Citra Kirana</td>
              <td class="px-4 py-3 text-center text-slate-700">5A</td>
              <td class="px-4 py-3 text-left text-slate-600">Sari Wulandari, S.Pd.</td>
              <td class="px-4 py-3 text-center text-slate-600">P</td>
              <td class="px-4 py-3 text-right whitespace-nowrap">
                <button type="button" onclick="editStudentRecord('stu-3')" class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold mr-1">Edit</button>
                <button type="button" onclick="deleteStudentRecord('stu-3')" class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold">Hapus</button>
              </td>
            </tr>
          
            <tr class="hover:bg-slate-50/80">
              <td class="px-4 py-3 font-mono text-slate-700">2026004</td>
              <td class="px-4 py-3 font-semibold text-slate-900">Dimas Arya</td>
              <td class="px-4 py-3 text-center text-slate-700">5A</td>
              <td class="px-4 py-3 text-left text-slate-600">Sari Wulandari, S.Pd.</td>
              <td class="px-4 py-3 text-center text-slate-600">L</td>
              <td class="px-4 py-3 text-right whitespace-nowrap">
                <button type="button" onclick="editStudentRecord('stu-4')" class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold mr-1">Edit</button>
                <button type="button" onclick="deleteStudentRecord('stu-4')" class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold">Hapus</button>
              </td>
            </tr>
          </tbody>
            </table>
          </div>
        </div>

        <!-- Kelola Data Guru -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
            <div>
              <h3 class="text-lg font-bold text-slate-900">Data Guru &amp; Elemen Pembelajaran</h3>
              <p class="text-xs text-slate-500">Pisahkan beberapa elemen pembelajaran dengan tanda koma (,).</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button type="button" onclick="exportTeachersToExcel()" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition">
                Ekspor Guru (.xlsx)
              </button>
              <label class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition cursor-pointer">
                <span>Impor Guru</span>
                <input id="teachersExcelFileInput" type="file" accept=".xlsx,.xls,.csv" onchange="handleTeachersExcelFileSelect(event)" class="hidden">
              </label>
            </div>
          </div>

          <form id="teacherForm" onsubmit="handleTeacherFormSubmit(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-3">
            <input type="hidden" id="editingTeacherId" value="">
            <input id="teacherNameInput" type="text" required="" placeholder="Nama Guru" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <input id="teacherUsernameFormInput" type="text" required="" placeholder="Username Login" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <input id="teacherPasswordFormInput" type="text" required="" placeholder="Kata Sandi" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <input id="teacherClassFormInput" type="text" required="" placeholder="Kelas Ampu (5A)" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <input id="teacherElementsFormInput" type="text" required="" placeholder="Elemen 1, Elemen 2" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <div class="flex items-center gap-2">
              <button type="submit" class="flex-1 px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold transition">
                Simpan Guru
              </button>
              <button type="button" onclick="resetTeacherForm()" class="px-3 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-600 transition">
                Batal
              </button>
            </div>
          </form>

          <div class="table-scroll overflow-x-auto border border-slate-200 rounded-xl">
            <table class="min-w-full divide-y divide-slate-200 text-xs sm:text-sm">
              <thead class="bg-slate-50 text-slate-700 font-semibold">
                <tr>
                  <th class="px-4 py-3 text-left">Nama Guru</th>
                  <th class="px-4 py-3 text-left">Username</th>
                  <th class="px-4 py-3 text-center">Kelas</th>
                  <th class="px-4 py-3 text-left">Elemen Pembelajaran</th>
                  <th class="px-4 py-3 text-right">Aksi</th>
                </tr>
              </thead>
              <tbody id="adminTeachersTableBody" class="divide-y divide-slate-100 bg-white">
            <tr class="hover:bg-slate-50/80">
              <td class="px-4 py-3 font-semibold text-slate-900">Sari Wulandari, S.Pd.</td>
              <td class="px-4 py-3 font-mono text-slate-700">guru.sari</td>
              <td class="px-4 py-3 text-center text-slate-700">5A</td>
              <td class="px-4 py-3 text-slate-600 text-xs">Bilangan &amp; Operasi Hitung, Aljabar &amp; Pola Bilangan, Pengukuran &amp; Geometri</td>
              <td class="px-4 py-3 text-right whitespace-nowrap">
                <button type="button" onclick="editTeacherRecord('tch-1')" class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold mr-1">Edit</button>
                <button type="button" onclick="deleteTeacherRecord('tch-1')" class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold">Hapus</button>
              </td>
            </tr>
          
            <tr class="hover:bg-slate-50/80">
              <td class="px-4 py-3 font-semibold text-slate-900">Budi Santoso, S.Pd.</td>
              <td class="px-4 py-3 font-mono text-slate-700">guru.budi</td>
              <td class="px-4 py-3 text-center text-slate-700">5A</td>
              <td class="px-4 py-3 text-slate-600 text-xs">Analisis Data &amp; Peluang, Pemecahan Masalah Kontekstual</td>
              <td class="px-4 py-3 text-right whitespace-nowrap">
                <button type="button" onclick="editTeacherRecord('tch-2')" class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold mr-1">Edit</button>
                <button type="button" onclick="deleteTeacherRecord('tch-2')" class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold">Hapus</button>
              </td>
            </tr>
          </tbody>
            </table>
          </div>
        </div>

        <!-- Pengaturan Kredensial Admin -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs">
          <h3 class="text-base font-bold text-slate-900 mb-3">Pengaturan Akun Administrator</h3>
          <form id="adminCredForm" onsubmit="handleAdminCredentialsSave(event)" class="grid grid-cols-1 sm:grid-cols-3 gap-3 max-w-3xl">
            <input id="adminSettingUsername" type="text" required="" placeholder="Username Admin" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <input id="adminSettingPassword" type="text" required="" placeholder="Password Baru Admin" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <button type="submit" class="px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold transition">
              Perbarui Kredensial Admin
            </button>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer class="bg-white border-t border-slate-200 py-4 text-center text-xs text-slate-500">
    EduNilai • Sistem Penilaian Harian (H1–H5), ASTSGs &amp; ASASGs Berbasis Elemen Pembelajaran
  </footer>

  <script>
    const STORAGE_KEY = 'edunilai_state_v2';
    const DEFAULT_APPS_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbx8_nAEZqPBw35DdfZwW_aKp-xoY7yf3F3Hi0HUI5pIE_KKUcB0FJ-2U1BJUs_NCVRDxA/exec';
    const DEFAULT_APPS_SCRIPT_DEPLOYMENT_ID = extractDeploymentIdFromUrl(DEFAULT_APPS_SCRIPT_URL);
    const DEFAULT_EDUDRIVE_DB_NAME = 'Database EduDrive Sekolah';
    const GDRIVE_SCOPE = 'https://www.googleapis.com/auth/drive.file';
    const GDRIVE_DISCOVERY_DOC = 'https://www.googleapis.com/discovery/v1/apis/drive/v3/rest';

    function extractDeploymentIdFromUrl(urlStr) {
      const raw = String(urlStr || '').trim();
      if (!raw) return '';
      const match = raw.match(/\/macros\/s\/([^/?#]+)/i);
      return match && match[1] ? match[1].trim() : '';
    }

    function buildAppsScriptUrlFromDeploymentId(deploymentId) {
      const cleanId = String(deploymentId || '').trim();
      if (!cleanId) return '';
      return `https://script.google.com/macros/s/${encodeURIComponent(cleanId)}/exec`;
    }

    function createDefaultState() {
      const nowIso = new Date().toISOString();
      return {
        currentView: 'student',
        selectedStudentId: 'stu-1',
        loggedInTeacherId: null,
        activeLearningElement: 'Bilangan & Operasi Hitung',
        selectedTeacherClass: 'ALL',
        isAdminLoggedIn: false,
        lastUpdatedAt: nowIso,
        lastSyncAt: null,
        adminAccount: {
          username: 'admin',
          password: 'admin123'
        },
        students: [
          { id: 'stu-1', nisn: '2026001', name: 'Aulia Rahmawati', className: '5A', homeroomTeacher: 'Sari Wulandari, S.Pd.', gender: 'P' },
          { id: 'stu-2', nisn: '2026002', name: 'Bima Pratama', className: '5A', homeroomTeacher: 'Sari Wulandari, S.Pd.', gender: 'L' },
          { id: 'stu-3', nisn: '2026003', name: 'Citra Kirana', className: '5A', homeroomTeacher: 'Sari Wulandari, S.Pd.', gender: 'P' },
          { id: 'stu-4', nisn: '2026004', name: 'Dimas Arya', className: '5A', homeroomTeacher: 'Sari Wulandari, S.Pd.', gender: 'L' }
        ],
        teachers: [
          {
            id: 'tch-1',
            name: 'Sari Wulandari, S.Pd.',
            username: 'guru.sari',
            password: 'guru123',
            className: '5A',
            elements: [
              'Bilangan & Operasi Hitung',
              'Aljabar & Pola Bilangan',
              'Pengukuran & Geometri'
            ]
          },
          {
            id: 'tch-2',
            name: 'Budi Santoso, S.Pd.',
            username: 'guru.budi',
            password: 'guru123',
            className: '5A',
            elements: [
              'Analisis Data & Peluang',
              'Pemecahan Masalah Kontekstual'
            ]
          }
        ],
        grades: [
          {
            id: 'grd-1',
            studentId: 'stu-1',
            element: 'Bilangan & Operasi Hitung',
            semester: 'Ganjil',
            daily1: 88,
            daily2: 90,
            daily3: 86,
            daily4: 92,
            daily5: 89,
            astsgs: 90,
            asasgs: 91,
            note: 'Sangat teliti dalam operasi hitung campuran.'
          },
          {
            id: 'grd-2',
            studentId: 'stu-1',
            element: 'Aljabar & Pola Bilangan',
            semester: 'Ganjil',
            daily1: 85,
            daily2: 87,
            daily3: 88,
            daily4: 84,
            daily5: 86,
            astsgs: 86,
            asasgs: 88,
            note: 'Mampu menemukan pola bilangan dengan baik.'
          },
          {
            id: 'grd-3',
            studentId: 'stu-2',
            element: 'Bilangan & Operasi Hitung',
            semester: 'Ganjil',
            daily1: 78,
            daily2: 80,
            daily3: 76,
            daily4: 82,
            daily5: 79,
            astsgs: 80,
            asasgs: 81,
            note: 'Perlu penguatan ketelitian pada soal cerita.'
          },
          {
            id: 'grd-4',
            studentId: 'stu-3',
            element: 'Bilangan & Operasi Hitung',
            semester: 'Ganjil',
            daily1: 92,
            daily2: 94,
            daily3: 91,
            daily4: 95,
            daily5: 93,
            astsgs: 94,
            asasgs: 95,
            note: 'Konsisten memperoleh nilai sangat baik.'
          }
        ],
        gdrive: {
          clientId: '',
          apiKey: '',
          appsScriptUrl: DEFAULT_APPS_SCRIPT_URL,
          deploymentId: DEFAULT_APPS_SCRIPT_DEPLOYMENT_ID,
          syncRoomCode: 'edudrive-sekolah-utama',
          databaseName: DEFAULT_EDUDRIVE_DB_NAME,
          fileName: 'database-edudrive-sekolah.json',
          fileId: '',
          autoSync: true,
          connectedEmail: '',
          lastDriveSyncAt: null
        }
      };
    }

    let state = createDefaultState();
    let gapiInitialized = false;
    let tokenClient = null;
    let gdriveAccessToken = '';
    let gdriveAutoSyncTimer = null;
    let pendingGradesImportRows = [];

    // ---------------- Utilitas UI & Notifikasi ----------------
    function showToast(message, type = 'info') {
      try {
        const container = document.getElementById('toastContainer');
        if (!container) return;
        const colorMap = {
          success: 'bg-emerald-600 text-white border-emerald-700',
          error: 'bg-rose-600 text-white border-rose-700',
          warning: 'bg-amber-500 text-slate-950 border-amber-600',
          info: 'bg-slate-900 text-white border-slate-800'
        };
        const toast = document.createElement('div');
        toast.className = `pointer-events-auto rounded-xl border px-4 py-3 text-xs sm:text-sm font-medium shadow-lg transition-all ${colorMap[type] || colorMap.info}`;
        toast.textContent = message;
        container.appendChild(toast);
        setTimeout(() => {
          toast.classList.add('opacity-0', 'translate-y-1');
          setTimeout(() => toast.remove(), 250);
        }, 3200);
      } catch (err) {
        console.error('Gagal menampilkan notifikasi:', err);
      }
    }

    function openConfirmModal({ title = 'Konfirmasi', message = 'Lanjutkan tindakan ini?', okLabel = 'Ya, Lanjutkan' }) {
      return new Promise((resolve) => {
        const modal = document.getElementById('confirmModal');
        const titleEl = document.getElementById('confirmModalTitle');
        const msgEl = document.getElementById('confirmModalMessage');
        const okBtn = document.getElementById('confirmOkBtn');
        const cancelBtn = document.getElementById('confirmCancelBtn');

        if (!modal || !titleEl || !msgEl || !okBtn || !cancelBtn) {
          resolve(true);
          return;
        }

        titleEl.textContent = title;
        msgEl.textContent = message;
        okBtn.textContent = okLabel;

        modal.classList.remove('hidden');
        modal.classList.add('flex');

        const cleanup = (result) => {
          modal.classList.add('hidden');
          modal.classList.remove('flex');
          okBtn.removeEventListener('click', onOk);
          cancelBtn.removeEventListener('click', onCancel);
          resolve(result);
        };

        const onOk = () => cleanup(true);
        const onCancel = () => cleanup(false);

        okBtn.addEventListener('click', onOk);
        cancelBtn.addEventListener('click', onCancel);
      });
    }

    function escapeHtml(value) {
      return String(value ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function clampScore(value) {
      const num = Number(value);
      if (!Number.isFinite(num)) return 0;
      return Math.min(100, Math.max(0, Number(num.toFixed(1))));
    }

    function formatDateTimeId(isoStr) {
      if (!isoStr) return 'Belum pernah';
      const d = new Date(isoStr);
      if (Number.isNaN(d.getTime())) return String(isoStr);
      return d.toLocaleString('id-ID', {
        day: '2-digit',
        month: 'short',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      });
    }

    // ---------------- Perhitungan Nilai & Predikat ----------------
    function extractDailyScores(gradeOrScores) {
      if (Array.isArray(gradeOrScores)) {
        return [0, 1, 2, 3, 4].map((idx) => {
          const n = Number(gradeOrScores[idx]);
          return Number.isFinite(n) ? clampScore(n) : 0;
        });
      }
      const g = gradeOrScores && typeof gradeOrScores === 'object' ? gradeOrScores : {};
      return [
        Number.isFinite(Number(g.daily1)) ? clampScore(g.daily1) : 0,
        Number.isFinite(Number(g.daily2)) ? clampScore(g.daily2) : 0,
        Number.isFinite(Number(g.daily3)) ? clampScore(g.daily3) : 0,
        Number.isFinite(Number(g.daily4)) ? clampScore(g.daily4) : 0,
        Number.isFinite(Number(g.daily5)) ? clampScore(g.daily5) : 0
      ];
    }

    function extractAssessmentExtras(gradeOrObj) {
      const g = gradeOrObj && typeof gradeOrObj === 'object' ? gradeOrObj : {};
      const astsgs = Number.isFinite(Number(g.astsgs)) ? clampScore(g.astsgs) : 0;
      const asasgs = Number.isFinite(Number(g.asasgs)) ? clampScore(g.asasgs) : 0;
      return { astsgs, asasgs };
    }

    function getAssessmentLabelsBySemester(semester) {
      const isGenap = String(semester || '').trim().toLowerCase() === 'genap';
      return {
        isGenap,
        astsLabel: isGenap ? 'ASTSGn' : 'ASTSGs',
        asasLabel: isGenap ? 'ASASGn' : 'ASASGs'
      };
    }

    function computeFinalScore(gradeOrScores, extrasOverride) {
      const scores = extractDailyScores(gradeOrScores);
      const baseExtras = Array.isArray(gradeOrScores)
        ? { astsgs: 0, asasgs: 0 }
        : extractAssessmentExtras(gradeOrScores);

      const extras = extrasOverride && typeof extrasOverride === 'object'
        ? {
            astsgs: Number.isFinite(Number(extrasOverride.astsgs))
              ? clampScore(extrasOverride.astsgs)
              : baseExtras.astsgs,
            asasgs: Number.isFinite(Number(extrasOverride.asasgs))
              ? clampScore(extrasOverride.asasgs)
              : baseExtras.asasgs
          }
        : baseExtras;

      const dailySum = scores.reduce((acc, v) => acc + (Number.isFinite(v) ? v : 0), 0);
      const total = dailySum + extras.astsgs + extras.asasgs;
      return Number((total / 7).toFixed(1));
    }

    function getPredicateInfo(score) {
      const val = Number(score) || 0;
      if (val >= 90) {
        return {
          code: 'A',
          label: 'Sangat Baik',
          badgeCls: 'bg-emerald-100 text-emerald-800 border border-emerald-200'
        };
      }
      if (val >= 80) {
        return {
          code: 'B',
          label: 'Baik',
          badgeCls: 'bg-indigo-100 text-indigo-800 border border-indigo-200'
        };
      }
      if (val >= 70) {
        return {
          code: 'C',
          label: 'Cukup',
          badgeCls: 'bg-amber-100 text-amber-800 border border-amber-200'
        };
      }
      return {
        code: 'D',
        label: 'Perlu Bimbingan',
        badgeCls: 'bg-rose-100 text-rose-800 border border-rose-200'
      };
    }

    function updateSyncBadge() {
      const badge = document.getElementById('cloudSyncBadge');
      if (!badge) return;
      const dbName = state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME;
      const hasScript = hasAppsScriptEndpoint();
      badge.className = hasScript
        ? 'hidden sm:inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-emerald-50 text-emerald-700 border border-emerald-200'
        : 'hidden sm:inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-indigo-50 text-indigo-700 border border-indigo-200';
      badge.innerHTML = `<span class="w-2 h-2 rounded-full ${hasScript ? 'bg-emerald-500' : 'bg-indigo-500'}"></span>${escapeHtml(dbName)}`;
    }

    // ---------------- Penyimpanan State & Sinkronisasi ----------------
    function saveState(options = {}) {
      const { touchUpdatedAt = true, syncDrive = true } = options;
      try {
        if (touchUpdatedAt) {
          state.lastUpdatedAt = new Date().toISOString();
        }
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        updateSyncBadge();

        const adminLastSyncEl = document.getElementById('adminLastSyncText');
        if (adminLastSyncEl) {
          adminLastSyncEl.textContent = `Pembaruan terakhir: ${formatDateTimeId(state.lastUpdatedAt)} • Sinkron Drive: ${formatDateTimeId(state.gdrive?.lastDriveSyncAt)}`;
        }

        if (syncDrive && state.gdrive?.autoSync) {
          scheduleGoogleDriveAutoSync();
        }
      } catch (err) {
        console.error('Gagal menyimpan state lokal:', err);
      }
    }

    function loadStateFromStorage() {
      const fallback = createDefaultState();
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) {
          state = fallback;
          return;
        }
        const parsed = JSON.parse(raw);
        state = {
          ...fallback,
          ...parsed,
          adminAccount: {
            ...fallback.adminAccount,
            ...(parsed.adminAccount || {})
          },
          students: Array.isArray(parsed.students) ? parsed.students : fallback.students,
          teachers: Array.isArray(parsed.teachers) ? parsed.teachers : fallback.teachers,
          grades: Array.isArray(parsed.grades) ? parsed.grades : fallback.grades,
          gdrive: {
            ...fallback.gdrive,
            ...(parsed.gdrive || {}),
            appsScriptUrl: (parsed.gdrive && parsed.gdrive.appsScriptUrl) || DEFAULT_APPS_SCRIPT_URL,
            deploymentId: (parsed.gdrive && parsed.gdrive.deploymentId)
              || extractDeploymentIdFromUrl((parsed.gdrive && parsed.gdrive.appsScriptUrl) || DEFAULT_APPS_SCRIPT_URL),
            syncRoomCode: (parsed.gdrive && parsed.gdrive.syncRoomCode) || 'edudrive-sekolah-utama',
            databaseName: (parsed.gdrive && parsed.gdrive.databaseName) || DEFAULT_EDUDRIVE_DB_NAME,
            fileName: (parsed.gdrive && parsed.gdrive.fileName) || 'database-edudrive-sekolah.json'
          }
        };
      } catch (err) {
        console.error('Gagal memuat state dari penyimpanan lokal:', err);
        state = fallback;
      }
    }

    // ---------------- Navigasi Tampilan ----------------
    function switchView(viewName) {
      const target = ['student', 'teacher', 'admin'].includes(viewName) ? viewName : 'student';
      state.currentView = target;
      saveState({ touchUpdatedAt: false, syncDrive: false });

      const views = {
        student: document.getElementById('studentView'),
        teacher: document.getElementById('teacherView'),
        admin: document.getElementById('adminView')
      };

      const navBtns = {
        student: document.getElementById('navStudentBtn'),
        teacher: document.getElementById('navTeacherBtn'),
        admin: document.getElementById('navAdminBtn')
      };

      Object.keys(views).forEach((key) => {
        if (!views[key]) return;
        if (key === target) {
          views[key].classList.remove('hidden');
        } else {
          views[key].classList.add('hidden');
        }
      });

      Object.keys(navBtns).forEach((key) => {
        const btn = navBtns[key];
        if (!btn) return;
        if (key === target) {
          btn.className = 'px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 bg-indigo-600 text-white shadow-xs';
        } else {
          btn.className = 'px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 bg-slate-100 text-slate-700 hover:bg-slate-200';
        }
      });

      if (target === 'student') {
        populateStudentSelect();
        renderStudentReport();
      } else if (target === 'teacher') {
        renderTeacherSection();
      } else if (target === 'admin') {
        renderAdminSection();
      }
    }

    // ---------------- Portal Murid ----------------
    function populateStudentSelect() {
      const sel = document.getElementById('studentSelect');
      if (!sel) return;

      if (!state.students.length) {
        sel.innerHTML = '<option value="">Belum ada data murid</option>';
        state.selectedStudentId = '';
        return;
      }

      if (!state.students.some((s) => s.id === state.selectedStudentId)) {
        state.selectedStudentId = state.students[0].id;
      }

      sel.innerHTML = state.students
        .map(
          (s) =>
            `<option value="${escapeHtml(s.id)}" ${s.id === state.selectedStudentId ? 'selected' : ''}>${escapeHtml(s.name)} (${escapeHtml(s.nisn)} • ${escapeHtml(s.className)})</option>`
        )
        .join('');
    }

    function handleStudentSelectChange() {
      const sel = document.getElementById('studentSelect');
      if (!sel) return;
      state.selectedStudentId = sel.value;
      saveState({ touchUpdatedAt: false, syncDrive: false });
      renderStudentReport();
    }

    function searchStudentByNisnOrName() {
      const input = document.getElementById('studentNisnSearch');
      const query = (input?.value || '').trim().toLowerCase();
      if (!query) {
        showToast('Masukkan NISN atau nama murid terlebih dahulu.', 'warning');
        return;
      }

      const found = state.students.find(
        (s) =>
          String(s.nisn || '').trim().toLowerCase() === query ||
          String(s.nisn || '').trim().toLowerCase().includes(query) ||
          String(s.name || '').trim().toLowerCase().includes(query)
      );

      if (!found) {
        showToast(`Murid dengan kata kunci "${query}" tidak ditemukan.`, 'warning');
        return;
      }

      state.selectedStudentId = found.id;
      saveState({ touchUpdatedAt: false, syncDrive: false });
      populateStudentSelect();
      renderStudentReport();
      showToast(`Menampilkan hasil belajar ${found.name}.`, 'success');
    }

    function renderStudentReport() {
      const container = document.getElementById('studentReportContainer');
      if (!container) return;

      const student = state.students.find((s) => s.id === state.selectedStudentId) || state.students[0];
      if (!student) {
        container.innerHTML = `
          <div class="bg-white rounded-2xl border border-slate-200 p-8 text-center text-slate-500">
            Belum ada data murid tersedia. Silakan tambahkan data murid melalui Panel Admin.
          </div>
        `;
        return;
      }

      const studentGrades = state.grades.filter((g) => g.studentId === student.id);
      const computedRows = studentGrades.map((g) => {
        const daily = extractDailyScores(g);
        const extras = extractAssessmentExtras(g);
        const finalScore = computeFinalScore(g);
        const pred = getPredicateInfo(finalScore);
        const labels = getAssessmentLabelsBySemester(g.semester);
        return {
          ...g,
          daily,
          extras,
          finalScore,
          pred,
          labels
        };
      });

      const avgScore = computedRows.length
        ? (computedRows.reduce((acc, r) => acc + r.finalScore, 0) / computedRows.length).toFixed(1)
        : '0.0';
      const overallPred = getPredicateInfo(Number(avgScore));

      container.innerHTML = `
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
          <div class="lg:col-span-2 bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs">
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 pb-4 border-b border-slate-100">
              <div>
                <span class="text-xs font-semibold uppercase tracking-wider text-indigo-600">Identitas Murid</span>
                <h2 class="text-xl sm:text-2xl font-bold text-slate-900 mt-0.5">${escapeHtml(student.name)}</h2>
              </div>
              <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-semibold bg-slate-100 text-slate-700 border border-slate-200 self-start sm:self-auto">
                NISN: <span class="font-mono ml-1">${escapeHtml(student.nisn)}</span>
              </span>
            </div>

            <dl class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-4 text-sm">
              <div>
                <dt class="text-xs font-semibold text-slate-400">Kelas</dt>
                <dd class="font-bold text-slate-800 mt-0.5">${escapeHtml(student.className)}</dd>
              </div>
              <div>
                <dt class="text-xs font-semibold text-slate-400">Wali Kelas</dt>
                <dd class="font-bold text-slate-800 mt-0.5">${escapeHtml(student.homeroomTeacher || '-')}</dd>
              </div>
              <div>
                <dt class="text-xs font-semibold text-slate-400">Jenis Kelamin</dt>
                <dd class="font-bold text-slate-800 mt-0.5">${student.gender === 'P' ? 'Perempuan (P)' : 'Laki-laki (L)'}</dd>
              </div>
            </dl>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs flex flex-col justify-between">
            <div>
              <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Rata-Rata Capaian</span>
              <div class="flex items-baseline gap-3 mt-2">
                <span class="text-3xl font-extrabold text-indigo-700">${avgScore}</span>
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold ${overallPred.badgeCls}">
                  ${overallPred.code} &middot; ${overallPred.label}
                </span>
              </div>
            </div>
            <p class="text-xs text-slate-500 mt-4">
              Berdasarkan ${computedRows.length} elemen pembelajaran yang tercatat.
            </p>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-2xs space-y-4">
          <div class="flex items-center justify-between gap-2">
            <div>
              <h3 class="text-lg font-bold text-slate-900">Rekap Nilai per Elemen Pembelajaran</h3>
              <p class="text-xs text-slate-500">Rincian Nilai Harian (H1–H5), penilaian tengah/akhir semester, nilai akhir, dan predikat.</p>
            </div>
          </div>

          <div class="table-scroll overflow-x-auto border border-slate-200 rounded-xl">
            <table class="min-w-full divide-y divide-slate-200 text-xs sm:text-sm">
              <thead class="bg-slate-50 text-slate-700 font-semibold">
                <tr>
                  <th class="px-4 py-3 text-left">Elemen Pembelajaran</th>
                  <th class="px-3 py-3 text-center">Semester</th>
                  <th class="px-2.5 py-3 text-center">H1</th>
                  <th class="px-2.5 py-3 text-center">H2</th>
                  <th class="px-2.5 py-3 text-center">H3</th>
                  <th class="px-2.5 py-3 text-center">H4</th>
                  <th class="px-2.5 py-3 text-center">H5</th>
                  <th class="px-3 py-3 text-center">ASTS</th>
                  <th class="px-3 py-3 text-center">ASAS</th>
                  <th class="px-3 py-3 text-center">Nilai Akhir</th>
                  <th class="px-3 py-3 text-center">Predikat</th>
                  <th class="px-4 py-3 text-left">Catatan</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100 bg-white">
                ${
                  computedRows.length
                    ? computedRows
                        .map(
                          (r) => `
                            <tr class="hover:bg-slate-50/80">
                              <td class="px-4 py-3 font-semibold text-slate-900">${escapeHtml(r.element)}</td>
                              <td class="px-3 py-3 text-center text-slate-600">${escapeHtml(r.semester || 'Ganjil')}</td>
                              <td class="px-2.5 py-3 text-center font-mono">${r.daily[0].toFixed(1)}</td>
                              <td class="px-2.5 py-3 text-center font-mono">${r.daily[1].toFixed(1)}</td>
                              <td class="px-2.5 py-3 text-center font-mono">${r.daily[2].toFixed(1)}</td>
                              <td class="px-2.5 py-3 text-center font-mono">${r.daily[3].toFixed(1)}</td>
                              <td class="px-2.5 py-3 text-center font-mono">${r.daily[4].toFixed(1)}</td>
                              <td class="px-3 py-3 text-center font-mono text-indigo-700" title="${escapeHtml(r.labels.astsLabel)}">${r.extras.astsgs.toFixed(1)}</td>
                              <td class="px-3 py-3 text-center font-mono text-indigo-700" title="${escapeHtml(r.labels.asasLabel)}">${r.extras.asasgs.toFixed(1)}</td>
                              <td class="px-3 py-3 text-center font-extrabold text-slate-900">${r.finalScore.toFixed(1)}</td>
                              <td class="px-3 py-3 text-center">
                                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold ${r.pred.badgeCls}">
                                  ${r.pred.code} &middot; ${r.pred.label}
                                </span>
                              </td>
                              <td class="px-4 py-3 text-slate-600">${escapeHtml(r.note || '-')}</td>
                            </tr>
                          `
                        )
                        .join('')
                    : `
                      <tr>
                        <td colspan="12" class="px-4 py-8 text-center text-slate-500">
                          Belum ada nilai yang diinput untuk murid ini.
                        </td>
                      </tr>
                    `
                }
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    // ---------------- Login & Panel Guru ----------------
    function getLoggedInTeacher() {
      if (!state.loggedInTeacherId) return null;
      return state.teachers.find((t) => t.id === state.loggedInTeacherId) || null;
    }

    function getAllLearningElements(teacher = null) {
      const set = new Set();
      if (teacher && Array.isArray(teacher.elements)) {
        teacher.elements.forEach((el) => {
          if (String(el || '').trim()) set.add(String(el).trim());
        });
      }
      state.teachers.forEach((t) => {
        (t.elements || []).forEach((el) => {
          if (String(el || '').trim()) set.add(String(el).trim());
        });
      });
      state.grades.forEach((g) => {
        if (String(g.element || '').trim()) set.add(String(g.element).trim());
      });
      if (!set.size) {
        set.add('Bilangan & Operasi Hitung');
      }
      return Array.from(set);
    }

    function getAvailableClasses(teacher = null) {
      const set = new Set();
      (state.students || []).forEach((s) => {
        if (String(s.className || '').trim()) set.add(String(s.className).trim());
      });
      if (teacher && String(teacher.className || '').trim()) {
        set.add(String(teacher.className).trim());
      }
      (state.teachers || []).forEach((t) => {
        if (String(t.className || '').trim()) set.add(String(t.className).trim());
      });
      if (!set.size) {
        set.add('5A');
      }
      return Array.from(set);
    }

    function toggleClassGradeInputPanel(forceOpen = null) {
      const panel = document.getElementById('classGradeInputPanel');
      const btn = document.getElementById('toggleClassGradeViewBtn');
      if (!panel) return;

      const shouldOpen = typeof forceOpen === 'boolean'
        ? forceOpen
        : panel.classList.contains('hidden');

      if (shouldOpen) {
        panel.classList.remove('hidden');
        if (btn) {
          btn.className = 'px-3.5 py-1.5 rounded-xl bg-indigo-600 text-white border border-indigo-600 text-xs font-semibold transition shadow-2xs';
          btn.textContent = 'Tutup Input Tiap Kelas';
        }
        renderClassGradeInputPanel();
      } else {
        panel.classList.add('hidden');
        if (btn) {
          btn.className = 'px-3.5 py-1.5 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 text-xs font-semibold transition';
          btn.textContent = 'Input Nilai Tiap Kelas';
        }
      }
    }

    function handleClassGradeSelectChange(className) {
      state.selectedTeacherClass = String(className || 'ALL');
      saveState({ touchUpdatedAt: false, syncDrive: false });
      renderClassGradeInputPanel();
    }

    function getStudentsForSelectedTeacherClass() {
      const selectedClass = state.selectedTeacherClass || 'ALL';
      if (!selectedClass || selectedClass === 'ALL') {
        return state.students || [];
      }
      return (state.students || []).filter(
        (s) => String(s.className || '').trim().toLowerCase() === selectedClass.toLowerCase()
      );
    }

    function recalculateClassRowPreview(studentId) {
      const row = document.querySelector(`tr[data-class-student-id="${CSS.escape(studentId)}"]`);
      if (!row) return;
      const getVal = (field) => clampScore(row.querySelector(`[data-field="${field}"]`)?.value ?? 0);
      const daily = [getVal('daily1'), getVal('daily2'), getVal('daily3'), getVal('daily4'), getVal('daily5')];
      const astsgs = getVal('astsgs');
      const asasgs = getVal('asasgs');
      const finalScore = computeFinalScore(daily, { astsgs, asasgs });
      const cell = row.querySelector('[data-role="classRowFinal"]');
      if (cell) cell.textContent = finalScore.toFixed(1);
    }

    function renderClassGradeInputPanel() {
      const panel = document.getElementById('classGradeInputPanel');
      if (!panel || panel.classList.contains('hidden')) return;

      const teacher = getLoggedInTeacher();
      const classes = getAvailableClasses(teacher);
      const validClassOptions = ['ALL', ...classes];
      if (!validClassOptions.includes(state.selectedTeacherClass)) {
        state.selectedTeacherClass = teacher?.className && classes.includes(teacher.className)
          ? teacher.className
          : 'ALL';
      }

      const classSelect = document.getElementById('classGradeSelect');
      if (classSelect) {
        classSelect.innerHTML = [
          `<option value="ALL" ${state.selectedTeacherClass === 'ALL' ? 'selected' : ''}>Semua Kelas (${state.students.length} Murid)</option>`,
          ...classes.map((cls) => {
            const count = state.students.filter((s) => String(s.className || '').trim() === cls).length;
            return `<option value="${escapeHtml(cls)}" ${state.selectedTeacherClass === cls ? 'selected' : ''}>Kelas ${escapeHtml(cls)} (${count} Murid)</option>`;
          })
        ].join('');
      }

      const quickBtnsEl = document.getElementById('classGradeQuickButtons');
      if (quickBtnsEl) {
        const pills = [
          { value: 'ALL', label: 'Semua Kelas' },
          ...classes.map((cls) => ({ value: cls, label: `Kelas ${cls}` }))
        ];
        quickBtnsEl.innerHTML = pills
          .map((p) => {
            const active = state.selectedTeacherClass === p.value;
            return `
              <button
                type="button"
                onclick="handleClassGradeSelectChange('${escapeHtml(p.value)}')"
                class="px-3 py-1 rounded-xl text-xs font-semibold transition ${
                  active
                    ? 'bg-indigo-600 text-white shadow-2xs'
                    : 'bg-white text-slate-700 border border-indigo-200 hover:bg-indigo-100/60'
                }"
              >
                ${escapeHtml(p.label)}
              </button>
            `;
          })
          .join('');
      }

      const elementName = (document.getElementById('gradeElementInput')?.value || '').trim()
        || state.activeLearningElement
        || getAllLearningElements(teacher)[0];
      const semesterName = document.getElementById('gradeSemesterSelect')?.value || 'Ganjil';

      const subtitleEl = document.getElementById('classGradePanelSubtitle');
      if (subtitleEl) {
        const labelKelas = state.selectedTeacherClass === 'ALL' ? 'Semua Kelas' : `Kelas ${state.selectedTeacherClass}`;
        subtitleEl.textContent = `Menampilkan ${labelKelas} • Elemen: ${elementName} • Semester: ${semesterName}`;
      }

      const tbody = document.getElementById('classGradeInputTableBody');
      if (!tbody) return;

      const studentsInClass = getStudentsForSelectedTeacherClass();
      if (!studentsInClass.length) {
        tbody.innerHTML = `
          <tr>
            <td colspan="10" class="px-4 py-6 text-center text-slate-500">
              Tidak ada murid pada kelas terpilih.
            </td>
          </tr>
        `;
        return;
      }

      tbody.innerHTML = studentsInClass
        .map((stu) => {
          const existing = state.grades.find(
            (g) =>
              g.studentId === stu.id &&
              String(g.element || '').trim().toLowerCase() === elementName.toLowerCase() &&
              (g.semester || 'Ganjil') === semesterName
          );
          const daily = extractDailyScores(existing || {});
          const extras = extractAssessmentExtras(existing || {});
          const finalScore = computeFinalScore(daily, extras);

          return `
            <tr data-class-student-id="${escapeHtml(stu.id)}" class="hover:bg-slate-50/70">
              <td class="px-3 py-2">
                <div class="font-semibold text-slate-900">${escapeHtml(stu.name)}</div>
                <div class="text-[11px] text-slate-500">${escapeHtml(stu.nisn)} &bull; Kelas ${escapeHtml(stu.className)}</div>
              </td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="daily1" value="${daily[0]}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-slate-300 px-2 py-1 text-center text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="daily2" value="${daily[1]}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-slate-300 px-2 py-1 text-center text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="daily3" value="${daily[2]}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-slate-300 px-2 py-1 text-center text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="daily4" value="${daily[3]}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-slate-300 px-2 py-1 text-center text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="daily5" value="${daily[4]}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-slate-300 px-2 py-1 text-center text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="astsgs" value="${extras.astsgs}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-indigo-300 bg-indigo-50/40 px-2 py-1 text-center text-xs font-mono font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td class="px-1.5 py-2 text-center"><input type="number" min="0" max="100" step="0.1" data-field="asasgs" value="${extras.asasgs}" oninput="recalculateClassRowPreview('${escapeHtml(stu.id)}')" class="w-16 rounded-lg border border-indigo-300 bg-indigo-50/40 px-2 py-1 text-center text-xs font-mono font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" /></td>
              <td data-role="classRowFinal" class="px-3 py-2 text-center font-extrabold text-indigo-700">${finalScore.toFixed(1)}</td>
              <td class="px-3 py-2 text-right whitespace-nowrap">
                <button
                  type="button"
                  onclick="saveSingleClassRowGrade('${escapeHtml(stu.id)}')"
                  class="px-2.5 py-1 rounded-lg bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition"
                >
                  Simpan
                </button>
              </td>
            </tr>
          `;
        })
        .join('');
    }

    function upsertGradeRecord({ studentId, element, semester, daily, astsgs, asasgs, note = '' }) {
      const recordData = {
        studentId,
        element,
        semester,
        daily1: daily[0],
        daily2: daily[1],
        daily3: daily[2],
        daily4: daily[3],
        daily5: daily[4],
        astsgs,
        asasgs,
        note
      };
      const duplicateIdx = state.grades.findIndex(
        (g) =>
          g.studentId === studentId &&
          String(g.element || '').trim().toLowerCase() === element.toLowerCase() &&
          (g.semester || 'Ganjil') === semester
      );
      if (duplicateIdx !== -1) {
        state.grades[duplicateIdx] = { ...state.grades[duplicateIdx], ...recordData };
      } else {
        state.grades.push({
          id: `grd-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
          ...recordData
        });
      }
    }

    function saveSingleClassRowGrade(studentId) {
      const row = document.querySelector(`tr[data-class-student-id="${CSS.escape(studentId)}"]`);
      const stu = state.students.find((s) => s.id === studentId);
      if (!row || !stu) return;

      const element = (document.getElementById('gradeElementInput')?.value || '').trim()
        || state.activeLearningElement
        || 'Bilangan & Operasi Hitung';
      const semester = document.getElementById('gradeSemesterSelect')?.value || 'Ganjil';
      const getVal = (field) => clampScore(row.querySelector(`[data-field="${field}"]`)?.value ?? 0);
      const daily = [getVal('daily1'), getVal('daily2'), getVal('daily3'), getVal('daily4'), getVal('daily5')];
      const astsgs = getVal('astsgs');
      const asasgs = getVal('asasgs');

      upsertGradeRecord({ studentId, element, semester, daily, astsgs, asasgs });
      state.activeLearningElement = element;
      saveState({ touchUpdatedAt: true, syncDrive: true });
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      showToast(`Nilai ${stu.name} berhasil disimpan.`, 'success');
    }

    function saveAllClassGrades() {
      const rows = Array.from(document.querySelectorAll('#classGradeInputTableBody tr[data-class-student-id]'));
      if (!rows.length) {
        showToast('Tidak ada baris nilai kelas untuk disimpan.', 'warning');
        return;
      }

      const element = (document.getElementById('gradeElementInput')?.value || '').trim()
        || state.activeLearningElement
        || 'Bilangan & Operasi Hitung';
      const semester = document.getElementById('gradeSemesterSelect')?.value || 'Ganjil';

      let savedCount = 0;
      rows.forEach((row) => {
        const studentId = row.getAttribute('data-class-student-id');
        if (!studentId) return;
        const getVal = (field) => clampScore(row.querySelector(`[data-field="${field}"]`)?.value ?? 0);
        const daily = [getVal('daily1'), getVal('daily2'), getVal('daily3'), getVal('daily4'), getVal('daily5')];
        const astsgs = getVal('astsgs');
        const asasgs = getVal('asasgs');
        upsertGradeRecord({ studentId, element, semester, daily, astsgs, asasgs });
        savedCount += 1;
      });

      state.activeLearningElement = element;
      saveState({ touchUpdatedAt: true, syncDrive: true });
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      showToast(`${savedCount} nilai murid pada kelas terpilih berhasil disimpan.`, 'success');
    }

    function handleTeacherLogin(event) {
      event.preventDefault();
      const userVal = (document.getElementById('teacherUsernameInput')?.value || '').trim().toLowerCase();
      const passVal = (document.getElementById('teacherPasswordInput')?.value || '').trim();

      const matched = state.teachers.find(
        (t) =>
          String(t.username || '').trim().toLowerCase() === userVal &&
          String(t.password || '') === passVal
      );

      if (!matched) {
        showToast('Username atau kata sandi guru tidak sesuai.', 'error');
        return;
      }

      state.loggedInTeacherId = matched.id;
      if (Array.isArray(matched.elements) && matched.elements.length > 0) {
        state.activeLearningElement = matched.elements[0];
      }
      saveState({ touchUpdatedAt: false, syncDrive: false });
      document.getElementById('teacherLoginForm')?.reset();
      renderTeacherSection();
      showToast(`Selamat datang, ${matched.name}.`, 'success');
    }

    function handleTeacherLogout() {
      state.loggedInTeacherId = null;
      saveState({ touchUpdatedAt: false, syncDrive: false });
      renderTeacherSection();
      showToast('Anda telah keluar dari Panel Guru.', 'info');
    }

    function renderTeacherSection() {
      const loginCard = document.getElementById('teacherLoginCard');
      const workspace = document.getElementById('teacherWorkspace');
      const teacher = getLoggedInTeacher();

      if (!teacher) {
        loginCard?.classList.remove('hidden');
        workspace?.classList.add('hidden');
        return;
      }

      loginCard?.classList.add('hidden');
      workspace?.classList.remove('hidden');

      const nameBadge = document.getElementById('teacherActiveNameBadge');
      const metaText = document.getElementById('teacherActiveMetaText');
      if (nameBadge) nameBadge.textContent = teacher.name;
      if (metaText) {
        metaText.textContent = `Username: ${teacher.username} • Kelas Ampu: ${teacher.className} • ${(teacher.elements || []).length} Elemen Pembelajaran`;
      }

      populateGradeStudentSelect();
      populateTeacherFilters();
      renderActiveElementBar();
      renderClassGradeInputPanel();
      resetGradeForm();
      updateTeacherStats();
      renderTeacherGradesTable();
    }

    function populateGradeStudentSelect() {
      const sel = document.getElementById('gradeStudentSelect');
      if (!sel) return;
      if (!state.students.length) {
        sel.innerHTML = '<option value="">Belum ada murid</option>';
        return;
      }
      sel.innerHTML = state.students
        .map(
          (s) =>
            `<option value="${escapeHtml(s.id)}">${escapeHtml(s.name)} (${escapeHtml(s.nisn)} • ${escapeHtml(s.className)})</option>`
        )
        .join('');
    }

    function populateTeacherFilters() {
      const teacher = getLoggedInTeacher();
      const elements = getAllLearningElements(teacher);

      if (!elements.includes(state.activeLearningElement)) {
        state.activeLearningElement = elements[0] || 'Bilangan & Operasi Hitung';
      }

      const activeSelect = document.getElementById('activeElementSelect');
      if (activeSelect) {
        activeSelect.innerHTML = elements
          .map(
            (el) =>
              `<option value="${escapeHtml(el)}" ${el === state.activeLearningElement ? 'selected' : ''}>${escapeHtml(el)}</option>`
          )
          .join('');
      }

      const filterSelect = document.getElementById('filterTeacherElement');
      if (filterSelect) {
        const currentFilter = filterSelect.value || 'ALL';
        filterSelect.innerHTML = [
          '<option value="ALL">Semua Elemen</option>',
          ...elements.map(
            (el) =>
              `<option value="${escapeHtml(el)}" ${el === currentFilter ? 'selected' : ''}>${escapeHtml(el)}</option>`
          )
        ].join('');
      }

      const datalist = document.getElementById('learningElementSuggestions');
      if (datalist) {
        datalist.innerHTML = elements.map((el) => `<option value="${escapeHtml(el)}"></option>`).join('');
      }
    }

    function renderActiveElementBar() {
      const teacher = getLoggedInTeacher();
      const elements = getAllLearningElements(teacher);
      const displayEl = document.getElementById('activeElementDisplay');
      const chipsEl = document.getElementById('activeElementChips');

      if (displayEl) {
        displayEl.textContent = state.activeLearningElement || elements[0] || '-';
      }

      if (chipsEl) {
        chipsEl.innerHTML = elements
          .map((el) => {
            const isActive = el === state.activeLearningElement;
            return `
              <button
                type="button"
                onclick="setActiveLearningElement('${escapeHtml(el)}')"
                class="px-3 py-1.5 rounded-xl text-xs font-semibold transition ${
                  isActive
                    ? 'bg-indigo-600 text-white shadow-2xs'
                    : 'bg-white text-slate-700 border border-indigo-200 hover:bg-indigo-100/60'
                }"
              >
                ${escapeHtml(el)}
              </button>
            `;
          })
          .join('');
      }
    }

    function setActiveLearningElement(elementName) {
      const clean = String(elementName || '').trim();
      if (!clean) return;
      state.activeLearningElement = clean;
      saveState({ touchUpdatedAt: false, syncDrive: false });
      populateTeacherFilters();
      renderActiveElementBar();
      syncActiveElementToInputs();
      updateTeacherStats();
      showToast(`Elemen aktif diubah ke "${clean}".`, 'info');
    }

    function syncActiveElementToInputs() {
      const activeElem = state.activeLearningElement || '';
      const elemInput = document.getElementById('gradeElementInput');
      if (elemInput && activeElem) {
        elemInput.value = activeElem;
      }
      const filterElem = document.getElementById('filterTeacherElement');
      if (filterElem && activeElem) {
        filterElem.value = activeElem;
      }
      renderTeacherGradesTable();
    }

    function resetTeacherFilters() {
      const searchEl = document.getElementById('filterTeacherSearch');
      const elemEl = document.getElementById('filterTeacherElement');
      const semEl = document.getElementById('filterTeacherSemester');
      if (searchEl) searchEl.value = '';
      if (elemEl) elemEl.value = 'ALL';
      if (semEl) semEl.value = 'ALL';
      updateLiveGradeCalculator();
      renderTeacherGradesTable();
    }

    function getDailyFormInputs() {
      return [
        document.getElementById('gradeDaily1Input'),
        document.getElementById('gradeDaily2Input'),
        document.getElementById('gradeDaily3Input'),
        document.getElementById('gradeDaily4Input'),
        document.getElementById('gradeDaily5Input')
      ];
    }

    function getAssessmentExtraInputs() {
      return {
        astsgsInput: document.getElementById('gradeAstsgsInput'),
        asasgsInput: document.getElementById('gradeAsasgsInput')
      };
    }

    function updateLiveGradeCalculator() {
      try {
        const semSelect = document.getElementById('gradeSemesterSelect');
        const filterSem = document.getElementById('filterTeacherSemester');
        const activeSemester = semSelect
          ? semSelect.value
          : (filterSem && filterSem.value !== 'ALL' ? filterSem.value : 'Ganjil');
        const labels = getAssessmentLabelsBySemester(activeSemester);

        const astsLabelEl = document.querySelector('label[for="gradeAstsgsInput"]');
        const asasLabelEl = document.querySelector('label[for="gradeAsasgsInput"]');
        const astsInputEl = document.getElementById('gradeAstsgsInput');
        const asasInputEl = document.getElementById('gradeAsasgsInput');
        const headerAstsEl = document.getElementById('teacherHeaderAsts');
        const headerAsasEl = document.getElementById('teacherHeaderAsas');
        const hintEl = document.getElementById('gradesExcelHintText');

        if (astsLabelEl) astsLabelEl.textContent = labels.astsLabel;
        if (asasLabelEl) asasLabelEl.textContent = labels.asasLabel;
        if (astsInputEl) astsInputEl.setAttribute('aria-label', labels.astsLabel);
        if (asasInputEl) asasInputEl.setAttribute('aria-label', labels.asasLabel);
        if (headerAstsEl) headerAstsEl.textContent = labels.astsLabel;
        if (headerAsasEl) headerAsasEl.textContent = labels.asasLabel;
        if (hintEl) {
          hintEl.textContent = `Kolom didukung: NISN / Nama Murid, Elemen Pembelajaran, Semester, Harian 1–5, ${labels.astsLabel} (ASTSGs), ${labels.asasLabel} (ASASGs), Catatan.`;
        }

        const dailyInputs = getDailyFormInputs();
        const dailyScores = dailyInputs.map((inp) => clampScore(inp ? inp.value : 0));
        const { astsgsInput, asasgsInput } = getAssessmentExtraInputs();
        const astsgs = clampScore(astsgsInput ? astsgsInput.value : 0);
        const asasgs = clampScore(asasgsInput ? asasgsInput.value : 0);

        const finalScore = computeFinalScore(dailyScores, { astsgs, asasgs });
        const pred = getPredicateInfo(finalScore);

        const scoreEl = document.getElementById('liveFinalScorePreview');
        const predEl = document.getElementById('livePredicatePreview');
        if (scoreEl) scoreEl.textContent = finalScore.toFixed(1);
        if (predEl) {
          predEl.className = `inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold ${pred.badgeCls}`;
          predEl.textContent = `${pred.code} · ${pred.label}`;
        }
      } catch (err) {
        console.error('Gagal memperbarui kalkulator nilai langsung:', err);
      }
    }

    function handleGradeStudentChange() {
      const editingId = document.getElementById('editingGradeId')?.value;
      if (editingId) return;
      const studentId = document.getElementById('gradeStudentSelect')?.value;
      const elementVal = (document.getElementById('gradeElementInput')?.value || '').trim();
      const semesterVal = document.getElementById('gradeSemesterSelect')?.value || 'Ganjil';

      const existing = state.grades.find(
        (g) => g.studentId === studentId && g.element === elementVal && (g.semester || 'Ganjil') === semesterVal
      );
      if (existing) {
        const daily = extractDailyScores(existing);
        const extras = extractAssessmentExtras(existing);
        const inputs = getDailyFormInputs();
        inputs.forEach((inp, idx) => {
          if (inp) inp.value = daily[idx];
        });
        const { astsgsInput, asasgsInput } = getAssessmentExtraInputs();
        if (astsgsInput) astsgsInput.value = extras.astsgs;
        if (asasgsInput) asasgsInput.value = extras.asasgs;
        const noteEl = document.getElementById('gradeNoteInput');
        if (noteEl) noteEl.value = existing.note || '';
        updateLiveGradeCalculator();
      }
    }

    function resetGradeForm() {
      const editingIdEl = document.getElementById('editingGradeId');
      const titleEl = document.getElementById('gradeFormTitle');
      if (editingIdEl) editingIdEl.value = '';
      if (titleEl) titleEl.textContent = 'Input Nilai Murid';

      const elemInput = document.getElementById('gradeElementInput');
      if (elemInput) {
        elemInput.value = state.activeLearningElement || getAllLearningElements(getLoggedInTeacher())[0];
      }
      const semSelect = document.getElementById('gradeSemesterSelect');
      if (semSelect) semSelect.value = 'Ganjil';
      const noteInput = document.getElementById('gradeNoteInput');
      if (noteInput) noteInput.value = '';

      getDailyFormInputs().forEach((inp) => {
        if (inp) inp.value = '0';
      });
      const { astsgsInput, asasgsInput } = getAssessmentExtraInputs();
      if (astsgsInput) astsgsInput.value = '0';
      if (asasgsInput) asasgsInput.value = '0';

      updateLiveGradeCalculator();
    }

    function handleGradeFormSubmit(event) {
      event.preventDefault();
      const editingId = (document.getElementById('editingGradeId')?.value || '').trim();
      const studentId = (document.getElementById('gradeStudentSelect')?.value || '').trim();
      const element = (document.getElementById('gradeElementInput')?.value || '').trim();
      const semester = document.getElementById('gradeSemesterSelect')?.value || 'Ganjil';
      const note = (document.getElementById('gradeNoteInput')?.value || '').trim();

      if (!studentId) {
        showToast('Pilih murid terlebih dahulu.', 'warning');
        return;
      }
      if (!element) {
        showToast('Isi elemen pembelajaran terlebih dahulu.', 'warning');
        return;
      }

      const dailyInputs = getDailyFormInputs();
      const dailyScores = dailyInputs.map((inp) => clampScore(inp ? inp.value : 0));
      const { astsgsInput, asasgsInput } = getAssessmentExtraInputs();
      const astsgs = clampScore(astsgsInput ? astsgsInput.value : 0);
      const asasgs = clampScore(asasgsInput ? asasgsInput.value : 0);

      const payload = {
        studentId,
        element,
        semester,
        daily1: dailyScores[0],
        daily2: dailyScores[1],
        daily3: dailyScores[2],
        daily4: dailyScores[3],
        daily5: dailyScores[4],
        astsgs,
        asasgs,
        note
      };

      if (editingId) {
        const idx = state.grades.findIndex((g) => g.id === editingId);
        if (idx !== -1) {
          state.grades[idx] = { ...state.grades[idx], ...payload };
          showToast('Nilai berhasil diperbarui.', 'success');
        }
      } else {
        const duplicateIdx = state.grades.findIndex(
          (g) => g.studentId === studentId && g.element.toLowerCase() === element.toLowerCase() && (g.semester || 'Ganjil') === semester
        );
        if (duplicateIdx !== -1) {
          state.grades[duplicateIdx] = { ...state.grades[duplicateIdx], ...payload };
          showToast('Nilai yang sudah ada pada elemen & semester ini diperbarui.', 'success');
        } else {
          state.grades.push({
            id: `grd-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
            ...payload
          });
          showToast('Nilai baru berhasil disimpan.', 'success');
        }
      }

      state.activeLearningElement = element;
      saveState({ touchUpdatedAt: true, syncDrive: true });
      populateTeacherFilters();
      renderActiveElementBar();
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      resetGradeForm();
    }

    function editGradeRecord(gradeId) {
      const record = state.grades.find((g) => g.id === gradeId);
      if (!record) return;

      const editingIdEl = document.getElementById('editingGradeId');
      const titleEl = document.getElementById('gradeFormTitle');
      const studentSelect = document.getElementById('gradeStudentSelect');
      const elementInput = document.getElementById('gradeElementInput');
      const semesterSelect = document.getElementById('gradeSemesterSelect');
      const noteInput = document.getElementById('gradeNoteInput');

      if (editingIdEl) editingIdEl.value = record.id;
      if (titleEl) titleEl.textContent = 'Edit Nilai Murid';
      if (studentSelect) studentSelect.value = record.studentId;
      if (elementInput) elementInput.value = record.element;
      if (semesterSelect) semesterSelect.value = record.semester || 'Ganjil';
      if (noteInput) noteInput.value = record.note || '';

      const daily = extractDailyScores(record);
      getDailyFormInputs().forEach((inp, i) => {
        if (inp) inp.value = daily[i];
      });

      const extras = extractAssessmentExtras(record);
      const { astsgsInput, asasgsInput } = getAssessmentExtraInputs();
      if (astsgsInput) astsgsInput.value = extras.astsgs;
      if (asasgsInput) asasgsInput.value = extras.asasgs;

      updateLiveGradeCalculator();
      document.getElementById('gradeForm')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    async function deleteGradeRecord(gradeId) {
      const ok = await openConfirmModal({
        title: 'Hapus Data Nilai',
        message: 'Apakah Anda yakin ingin menghapus data nilai ini?',
        okLabel: 'Hapus'
      });
      if (!ok) return;

      state.grades = state.grades.filter((g) => g.id !== gradeId);
      saveState({ touchUpdatedAt: true, syncDrive: true });
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      showToast('Data nilai telah dihapus.', 'info');
    }

    function getFilteredTeacherGrades() {
      const searchQ = (document.getElementById('filterTeacherSearch')?.value || '').trim().toLowerCase();
      const elemFilter = document.getElementById('filterTeacherElement')?.value || 'ALL';
      const semFilter = document.getElementById('filterTeacherSemester')?.value || 'ALL';

      return state.grades
        .map((g) => {
          const student = state.students.find((s) => s.id === g.studentId);
          const finalScore = computeFinalScore(g);
          const pred = getPredicateInfo(finalScore);
          return {
            ...g,
            studentName: student ? student.name : 'Murid Terhapus',
            studentNisn: student ? student.nisn : '-',
            studentClass: student ? student.className : '-',
            finalScore,
            pred
          };
        })
        .filter((item) => {
          if (elemFilter !== 'ALL' && item.element !== elemFilter) return false;
          if (semFilter !== 'ALL' && (item.semester || 'Ganjil') !== semFilter) return false;
          if (searchQ) {
            const hay = `${item.studentName} ${item.studentNisn} ${item.element}`.toLowerCase();
            if (!hay.includes(searchQ)) return false;
          }
          return true;
        });
    }

    function updateTeacherStats() {
      const grid = document.getElementById('teacherStatsGrid');
      if (!grid) return;

      const activeElem = state.activeLearningElement || '-';
      const activeGrades = state.grades.filter((g) => g.element === activeElem);
      const avgActive = activeGrades.length
        ? (activeGrades.reduce((sum, g) => sum + computeFinalScore(g), 0) / activeGrades.length).toFixed(1)
        : '0.0';
      const passCount = activeGrades.filter((g) => computeFinalScore(g) >= 75).length;

      grid.innerHTML = `
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Total Murid</p>
          <p class="text-2xl font-extrabold text-slate-900 mt-1">${state.students.length}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Nilai pada Elemen Aktif</p>
          <p class="text-2xl font-extrabold text-indigo-700 mt-1">${activeGrades.length}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Rata-Rata Elemen Aktif</p>
          <p class="text-2xl font-extrabold text-slate-900 mt-1">${avgActive}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Tuntas (&ge; 75.0)</p>
          <p class="text-2xl font-extrabold text-emerald-700 mt-1">${passCount}</p>
        </div>
      `;
    }

    function renderTeacherGradesTable() {
      const tbody = document.getElementById('teacherGradesTableBody');
      if (!tbody) return;

      const rows = getFilteredTeacherGrades();
      if (!rows.length) {
        tbody.innerHTML = `
          <tr>
            <td colspan="13" class="px-4 py-8 text-center text-slate-500">
              Tidak ada data nilai yang sesuai dengan filter saat ini.
            </td>
          </tr>
        `;
        return;
      }

      tbody.innerHTML = rows
        .map((item) => {
          const daily = extractDailyScores(item);
          const extras = extractAssessmentExtras(item);
          return `
            <tr class="hover:bg-slate-50/80 transition">
              <td class="px-3 py-3">
                <div class="font-semibold text-slate-900">${escapeHtml(item.studentName)}</div>
                <div class="text-xs text-slate-500">${escapeHtml(item.studentNisn)} &bull; ${escapeHtml(item.studentClass)}</div>
              </td>
              <td class="px-3 py-3 font-medium text-slate-800">${escapeHtml(item.element)}</td>
              <td class="px-3 py-3 text-center text-slate-600">${escapeHtml(item.semester || 'Ganjil')}</td>
              <td class="px-2.5 py-3 text-center font-mono">${daily[0].toFixed(1)}</td>
              <td class="px-2.5 py-3 text-center font-mono">${daily[1].toFixed(1)}</td>
              <td class="px-2.5 py-3 text-center font-mono">${daily[2].toFixed(1)}</td>
              <td class="px-2.5 py-3 text-center font-mono">${daily[3].toFixed(1)}</td>
              <td class="px-2.5 py-3 text-center font-mono">${daily[4].toFixed(1)}</td>
              <td class="px-2.5 py-3 text-center font-mono font-semibold text-indigo-700">${extras.astsgs.toFixed(1)}</td>
              <td class="px-2.5 py-3 text-center font-mono font-semibold text-indigo-700">${extras.asasgs.toFixed(1)}</td>
              <td class="px-3 py-3 text-center font-bold text-slate-900">${item.finalScore.toFixed(1)}</td>
              <td class="px-3 py-3 text-center">
                <span class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-semibold ${item.pred.badgeCls}">
                  ${item.pred.code}
                </span>
              </td>
              <td class="px-3 py-3 text-right whitespace-nowrap">
                <button
                  type="button"
                  onclick="editGradeRecord('${escapeHtml(item.id)}')"
                  class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold transition mr-1"
                >
                  Edit
                </button>
                <button
                  type="button"
                  onclick="deleteGradeRecord('${escapeHtml(item.id)}')"
                  class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold transition"
                >
                  Hapus
                </button>
              </td>
            </tr>
          `;
        })
        .join('');
    }

    // ---------------- Impor & Ekspor Excel / CSV ----------------
    function pickRowField(row, candidates) {
      if (!row || typeof row !== 'object') return '';
      const keys = Object.keys(row);
      for (const cand of candidates) {
        const target = cand.toLowerCase().replace(/[^a-z0-9]/g, '');
        const matchedKey = keys.find((k) => k.toLowerCase().replace(/[^a-z0-9]/g, '') === target);
        if (matchedKey !== undefined && row[matchedKey] !== undefined && row[matchedKey] !== null) {
          return row[matchedKey];
        }
      }
      return '';
    }

    function parseScoreCell(val) {
      if (val === '' || val === null || val === undefined) return 0;
      const normalized = String(val).replace(',', '.').trim();
      const num = Number(normalized);
      return Number.isFinite(num) ? clampScore(num) : 0;
    }

    function readSpreadsheetRows(file) {
      return new Promise((resolve, reject) => {
        if (!window.XLSX) {
          reject(new Error('Pustaka pembaca Excel (XLSX) belum termuat.'));
          return;
        }
        const reader = new FileReader();
        reader.onload = (e) => {
          try {
            const data = new Uint8Array(e.target.result);
            const workbook = window.XLSX.read(data, { type: 'array' });
            const firstSheetName = workbook.SheetNames[0];
            const worksheet = workbook.Sheets[firstSheetName];
            const jsonRows = window.XLSX.utils.sheet_to_json(worksheet, { defval: '' });
            resolve(jsonRows);
          } catch (err) {
            reject(err);
          }
        };
        reader.onerror = () => reject(new Error('Gagal membaca file yang dipilih.'));
        reader.readAsArrayBuffer(file);
      });
    }

    function exportRowsToExcel(rows, fileName, sheetName = 'Data') {
      if (!window.XLSX) {
        showToast('Pustaka ekspor Excel belum tersedia.', 'error');
        return;
      }
      const ws = window.XLSX.utils.json_to_sheet(rows);
      const wb = window.XLSX.utils.book_new();
      window.XLSX.utils.book_append_sheet(wb, ws, sheetName);
      window.XLSX.writeFile(wb, fileName);
      showToast(`File ${fileName} berhasil diunduh.`, 'success');
    }

    function downloadGradesTemplate() {
      const sampleRows = [
        {
          NISN: '2026001',
          Nama_Murid: 'Aulia Rahmawati',
          Elemen_Pembelajaran: state.activeLearningElement || 'Bilangan & Operasi Hitung',
          Semester: 'Ganjil',
          Harian_1: 88,
          Harian_2: 90,
          Harian_3: 87,
          Harian_4: 91,
          Harian_5: 89,
          ASTSGs: 90,
          ASASGs: 92,
          Catatan: 'Sangat baik'
        }
      ];
      exportRowsToExcel(sampleRows, 'template-nilai-edunilai.xlsx', 'Nilai');
    }

    function exportFilteredGradesToExcel() {
      const rows = getFilteredTeacherGrades().map((g) => {
        const daily = extractDailyScores(g);
        const extras = extractAssessmentExtras(g);
        return {
          NISN: g.studentNisn,
          Nama_Murid: g.studentName,
          Kelas: g.studentClass,
          Elemen_Pembelajaran: g.element,
          Semester: g.semester || 'Ganjil',
          Harian_1: daily[0],
          Harian_2: daily[1],
          Harian_3: daily[2],
          Harian_4: daily[3],
          Harian_5: daily[4],
          ASTSGs: extras.astsgs,
          ASASGs: extras.asasgs,
          Nilai_Akhir: g.finalScore,
          Predikat: g.pred.code,
          Catatan: g.note || ''
        };
      });
      if (!rows.length) {
        showToast('Tidak ada data nilai untuk diekspor.', 'warning');
        return;
      }
      exportRowsToExcel(rows, 'rekap-nilai-murid.xlsx', 'RekapNilai');
    }

    async function handleGradesExcelFileSelect(event) {
      const file = event?.target?.files?.[0];
      if (!file) return;

      try {
        const rawRows = await readSpreadsheetRows(file);
        if (!rawRows.length) {
          showToast('File kosong atau tidak memiliki baris data.', 'warning');
          return;
        }

        const mapped = [];
        for (const r of rawRows) {
          const nisnRaw = String(pickRowField(r, ['nisn', 'no_induk']) || '').trim();
          const nameRaw = String(pickRowField(r, ['nama_murid', 'nama', 'murid', 'student']) || '').trim();
          const student = state.students.find(
            (s) =>
              (nisnRaw && String(s.nisn).trim() === nisnRaw) ||
              (nameRaw && String(s.name).trim().toLowerCase() === nameRaw.toLowerCase())
          );
          if (!student) continue;

          const element = String(
            pickRowField(r, ['elemen_pembelajaran', 'elemen', 'learning_element']) ||
            state.activeLearningElement ||
            'Bilangan & Operasi Hitung'
          ).trim();
          const semester = String(pickRowField(r, ['semester', 'sem']) || 'Ganjil').trim() || 'Ganjil';
          const daily1 = parseScoreCell(pickRowField(r, ['harian_1', 'h1', 'daily1', 'nh1']));
          const daily2 = parseScoreCell(pickRowField(r, ['harian_2', 'h2', 'daily2', 'nh2']));
          const daily3 = parseScoreCell(pickRowField(r, ['harian_3', 'h3', 'daily3', 'nh3']));
          const daily4 = parseScoreCell(pickRowField(r, ['harian_4', 'h4', 'daily4', 'nh4']));
          const daily5 = parseScoreCell(pickRowField(r, ['harian_5', 'h5', 'daily5', 'nh5']));
          const astsgs = parseScoreCell(pickRowField(r, ['astsgn', 'astsgs', 'asts', 'pts']));
          const asasgs = parseScoreCell(pickRowField(r, ['asasgn', 'asasgs', 'asas', 'pas']));
          const note = String(pickRowField(r, ['catatan', 'note', 'keterangan']) || '').trim();

          mapped.push({
            studentId: student.id,
            studentName: student.name,
            studentNisn: student.nisn,
            element,
            semester,
            daily1,
            daily2,
            daily3,
            daily4,
            daily5,
            astsgs,
            asasgs,
            note
          });
        }

        if (!mapped.length) {
          showToast('Tidak ada baris nilai yang cocok dengan data murid terdaftar.', 'warning');
          return;
        }

        let importedCount = 0;
        for (const item of mapped) {
          const idx = state.grades.findIndex(
            (g) =>
              g.studentId === item.studentId &&
              g.element.toLowerCase() === item.element.toLowerCase() &&
              (g.semester || 'Ganjil').toLowerCase() === item.semester.toLowerCase()
          );
          const recordData = {
            studentId: item.studentId,
            element: item.element,
            semester: item.semester,
            daily1: item.daily1,
            daily2: item.daily2,
            daily3: item.daily3,
            daily4: item.daily4,
            daily5: item.daily5,
            astsgs: item.astsgs,
            asasgs: item.asasgs,
            note: item.note
          };
          if (idx !== -1) {
            state.grades[idx] = { ...state.grades[idx], ...recordData };
          } else {
            state.grades.push({
              id: `grd-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
              ...recordData
            });
          }
          importedCount += 1;
        }

        clearGradesImportPreview();
        persistImportedEntitiesToDatabase();
        populateTeacherFilters();
        updateTeacherStats();
        renderTeacherGradesTable();
        renderStudentReport();
        showToast(`${importedCount} data nilai berhasil diimpor dan otomatis tersimpan ke database nilai.`, 'success');
      } catch (err) {
        console.error('Gagal membaca file nilai:', err);
        showToast(err.message || 'Gagal memproses file impor nilai.', 'error');
      } finally {
        if (event?.target) event.target.value = '';
      }
    }

    function commitGradesImport() {
      if (!pendingGradesImportRows.length) return;
      for (const item of pendingGradesImportRows) {
        const idx = state.grades.findIndex(
          (g) =>
            g.studentId === item.studentId &&
            g.element.toLowerCase() === item.element.toLowerCase() &&
            (g.semester || 'Ganjil').toLowerCase() === item.semester.toLowerCase()
        );
        const recordData = {
          studentId: item.studentId,
          element: item.element,
          semester: item.semester,
          daily1: item.daily1,
          daily2: item.daily2,
          daily3: item.daily3,
          daily4: item.daily4,
          daily5: item.daily5,
          astsgs: item.astsgs,
          asasgs: item.asasgs,
          note: item.note
        };
        if (idx !== -1) {
          state.grades[idx] = { ...state.grades[idx], ...recordData };
        } else {
          state.grades.push({
            id: `grd-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
            ...recordData
          });
        }
      }

      const count = pendingGradesImportRows.length;
      clearGradesImportPreview();
      saveState({ touchUpdatedAt: true, syncDrive: true });
      populateTeacherFilters();
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      showToast(`${count} data nilai berhasil disimpan.`, 'success');
    }

    function clearGradesImportPreview() {
      pendingGradesImportRows = [];
      const previewEl = document.getElementById('gradesImportPreviewContainer');
      if (previewEl) {
        previewEl.innerHTML = '';
        previewEl.classList.add('hidden');
      }
    }

    function exportStudentsToExcel() {
      const rows = state.students.map((s) => ({
        NISN: s.nisn,
        Nama_Murid: s.name,
        Kelas: s.className,
        Wali_Kelas: s.homeroomTeacher || '',
        Jenis_Kelamin: s.gender || 'L'
      }));
      exportRowsToExcel(rows, 'data-murid.xlsx', 'Murid');
    }

    function persistImportedStudentsToDatabase() {
      const snapshot = buildDatabaseSnapshotPayload();
      const roomCode = (state.gdrive?.syncRoomCode || '').trim()
        || ((state.gdrive?.fileId || '').startsWith('free-')
          ? state.gdrive.fileId.replace(/^free-/, '')
          : `${(state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME).toLowerCase().replace(/[^a-z0-9-_]/g, '-') || 'edudrive-sekolah'}-gratis`);

      saveFreeDriveDatabase(roomCode, snapshot);
      state.gdrive = {
        ...state.gdrive,
        syncRoomCode: roomCode,
        fileId: state.gdrive?.fileId || `free-${roomCode}`
      };
      saveState({ touchUpdatedAt: true, syncDrive: true });
    }

    function persistImportedEntitiesToDatabase() {
      persistImportedStudentsToDatabase();
    }

    async function handleStudentsExcelFileSelect(event) {
      const file = event?.target?.files?.[0];
      if (!file) return;
      try {
        const rawRows = await readSpreadsheetRows(file);
        let importedCount = 0;
        for (const r of rawRows) {
          const nisn = String(pickRowField(r, ['nisn', 'no_induk', 'id']) || '').trim();
          const name = String(pickRowField(r, ['nama_murid', 'nama', 'name', 'murid']) || '').trim();
          const className = String(pickRowField(r, ['kelas', 'class', 'rombel']) || '5A').trim() || '5A';
          const homeroomTeacher = String(pickRowField(r, ['wali_kelas', 'walikelas', 'wali kelas', 'homeroom_teacher', 'homeroom']) || '').trim();
          const genderRaw = String(pickRowField(r, ['jenis_kelamin', 'jk', 'gender', 'lp']) || 'L').trim().toUpperCase();
          const gender = genderRaw.startsWith('P') ? 'P' : 'L';

          if (!nisn || !name) continue;
          const existingIdx = state.students.findIndex((s) => String(s.nisn).trim() === nisn);
          if (existingIdx !== -1) {
            state.students[existingIdx] = { ...state.students[existingIdx], nisn, name, className, homeroomTeacher, gender };
          } else {
            state.students.push({
              id: `stu-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
              nisn,
              name,
              className,
              homeroomTeacher,
              gender
            });
          }
          importedCount += 1;
        }

        if (!importedCount) {
          showToast('Tidak ada data murid valid pada file.', 'warning');
          return;
        }

        persistImportedStudentsToDatabase();
        updateAdminStats();
        renderGoogleDrivePanel();
        renderAdminStudentsTable();
        populateStudentSelect();
        populateGradeStudentSelect();
        renderStudentReport();
        showToast(`${importedCount} data murid berhasil diimpor dan otomatis tersimpan ke database.`, 'success');
      } catch (err) {
        console.error('Gagal impor murid:', err);
        showToast(err.message || 'Gagal mengimpor data murid.', 'error');
      } finally {
        if (event?.target) event.target.value = '';
      }
    }

    function exportTeachersToExcel() {
      const rows = state.teachers.map((t) => ({
        Nama_Guru: t.name,
        Username: t.username,
        Password: t.password,
        Kelas: t.className,
        Elemen_Pembelajaran: (t.elements || []).join(', ')
      }));
      exportRowsToExcel(rows, 'data-guru.xlsx', 'Guru');
    }

    async function handleTeachersExcelFileSelect(event) {
      const file = event?.target?.files?.[0];
      if (!file) return;
      try {
        const rawRows = await readSpreadsheetRows(file);
        let importedCount = 0;
        for (const r of rawRows) {
          const name = String(pickRowField(r, ['nama_guru', 'nama', 'name', 'guru']) || '').trim();
          const username = String(pickRowField(r, ['username', 'user']) || '').trim();
          const password = String(pickRowField(r, ['password', 'sandi', 'kata_sandi']) || 'guru123').trim() || 'guru123';
          const className = String(pickRowField(r, ['kelas', 'class', 'rombel']) || '5A').trim() || '5A';
          const elementsRaw = String(pickRowField(r, ['elemen_pembelajaran', 'elemen', 'elements']) || '').trim();
          const elements = elementsRaw
            ? elementsRaw.split(',').map((s) => s.trim()).filter(Boolean)
            : ['Bilangan & Operasi Hitung'];

          if (!name || !username) continue;
          const existingIdx = state.teachers.findIndex(
            (t) => String(t.username).trim().toLowerCase() === username.toLowerCase()
          );
          if (existingIdx !== -1) {
            state.teachers[existingIdx] = { ...state.teachers[existingIdx], name, username, password, className, elements };
          } else {
            state.teachers.push({
              id: `tch-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
              name,
              username,
              password,
              className,
              elements
            });
          }
          importedCount += 1;
        }

        if (!importedCount) {
          showToast('Tidak ada data guru valid pada file.', 'warning');
          return;
        }

        persistImportedEntitiesToDatabase();
        updateAdminStats();
        renderGoogleDrivePanel();
        renderAdminTeachersTable();
        populateTeacherFilters();
        renderActiveElementBar();
        showToast(`${importedCount} data guru berhasil diimpor dan otomatis tersimpan ke database.`, 'success');
      } catch (err) {
        console.error('Gagal impor guru:', err);
        showToast(err.message || 'Gagal mengimpor data guru.', 'error');
      } finally {
        if (event?.target) event.target.value = '';
      }
    }

    // ---------------- Login & Panel Admin ----------------
    function handleAdminLogin(event) {
      event.preventDefault();
      const userVal = (document.getElementById('adminUsernameInput')?.value || '').trim();
      const passVal = (document.getElementById('adminPasswordInput')?.value || '').trim();

      if (userVal === state.adminAccount.username && passVal === state.adminAccount.password) {
        state.isAdminLoggedIn = true;
        saveState({ touchUpdatedAt: false, syncDrive: false });
        document.getElementById('adminLoginForm')?.reset();
        renderAdminSection();
        showToast('Berhasil masuk ke Panel Admin.', 'success');
      } else {
        showToast('Username atau kata sandi admin salah.', 'error');
      }
    }

    function handleAdminLogout() {
      state.isAdminLoggedIn = false;
      saveState({ touchUpdatedAt: false, syncDrive: false });
      renderAdminSection();
      showToast('Keluar dari Panel Admin.', 'info');
    }

    function renderAdminSection() {
      const loginCard = document.getElementById('adminLoginCard');
      const workspace = document.getElementById('adminWorkspace');

      if (!state.isAdminLoggedIn) {
        loginCard?.classList.remove('hidden');
        workspace?.classList.add('hidden');
        return;
      }

      loginCard?.classList.add('hidden');
      workspace?.classList.remove('hidden');

      const adminLastSyncEl = document.getElementById('adminLastSyncText');
      if (adminLastSyncEl) {
        adminLastSyncEl.textContent = `Pembaruan terakhir: ${formatDateTimeId(state.lastUpdatedAt)} • Sinkron Drive: ${formatDateTimeId(state.gdrive?.lastDriveSyncAt)}`;
      }

      const setUserEl = document.getElementById('adminSettingUsername');
      const setPassEl = document.getElementById('adminSettingPassword');
      if (setUserEl) setUserEl.value = state.adminAccount.username;
      if (setPassEl) setPassEl.value = state.adminAccount.password;

      updateAdminStats();
      renderGoogleDrivePanel();
      renderAdminStudentsTable();
      renderAdminTeachersTable();
    }

    function updateAdminStats() {
      const grid = document.getElementById('adminStatsGrid');
      if (!grid) return;

      grid.innerHTML = `
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Jumlah Murid</p>
          <p class="text-2xl font-extrabold text-slate-900 mt-1">${state.students.length}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Jumlah Guru</p>
          <p class="text-2xl font-extrabold text-indigo-700 mt-1">${state.teachers.length}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Total Entri Nilai</p>
          <p class="text-2xl font-extrabold text-slate-900 mt-1">${state.grades.length}</p>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs">
          <p class="text-xs font-semibold text-slate-400">Status Google Drive</p>
          <p class="text-sm font-bold text-emerald-700 mt-2 truncate">${state.gdrive?.fileId ? 'Database Terhubung' : 'Belum Terhubung'}</p>
        </div>
      `;
    }

    function resetStudentForm() {
      const editId = document.getElementById('editingStudentId');
      if (editId) editId.value = '';
      document.getElementById('studentForm')?.reset();
    }

    function handleStudentFormSubmit(event) {
      event.preventDefault();
      const editingId = (document.getElementById('editingStudentId')?.value || '').trim();
      const nisn = (document.getElementById('studentNisnInput')?.value || '').trim();
      const name = (document.getElementById('studentNameInput')?.value || '').trim();
      const className = (document.getElementById('studentClassInput')?.value || '').trim() || '5A';
      const homeroomTeacher = (document.getElementById('studentHomeroomInput')?.value || '').trim();
      const gender = document.getElementById('studentGenderInput')?.value || 'L';

      if (!nisn || !name) {
        showToast('NISN dan nama murid wajib diisi.', 'warning');
        return;
      }

      if (editingId) {
        const idx = state.students.findIndex((s) => s.id === editingId);
        if (idx !== -1) {
          state.students[idx] = { ...state.students[idx], nisn, name, className, homeroomTeacher, gender };
          showToast('Data murid diperbarui.', 'success');
        }
      } else {
        state.students.push({
          id: `stu-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
          nisn,
          name,
          className,
          homeroomTeacher,
          gender
        });
        showToast('Murid baru ditambahkan.', 'success');
      }

      saveState({ touchUpdatedAt: true, syncDrive: true });
      resetStudentForm();
      updateAdminStats();
      renderAdminStudentsTable();
      populateStudentSelect();
      populateGradeStudentSelect();
      renderStudentReport();
    }

    function editStudentRecord(studentId) {
      const stu = state.students.find((s) => s.id === studentId);
      if (!stu) return;
      document.getElementById('editingStudentId').value = stu.id;
      document.getElementById('studentNisnInput').value = stu.nisn;
      document.getElementById('studentNameInput').value = stu.name;
      document.getElementById('studentClassInput').value = stu.className;
      const homeroomEl = document.getElementById('studentHomeroomInput');
      if (homeroomEl) homeroomEl.value = stu.homeroomTeacher || '';
      document.getElementById('studentGenderInput').value = stu.gender || 'L';
      document.getElementById('studentForm')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    async function deleteStudentRecord(studentId) {
      const ok = await openConfirmModal({
        title: 'Hapus Data Murid',
        message: 'Menghapus murid juga akan menghapus nilai yang terkait dengan murid ini. Lanjutkan?',
        okLabel: 'Hapus Murid'
      });
      if (!ok) return;

      state.students = state.students.filter((s) => s.id !== studentId);
      state.grades = state.grades.filter((g) => g.studentId !== studentId);
      if (state.selectedStudentId === studentId) {
        state.selectedStudentId = state.students[0]?.id || '';
      }

      saveState({ touchUpdatedAt: true, syncDrive: true });
      updateAdminStats();
      renderAdminStudentsTable();
      populateStudentSelect();
      populateGradeStudentSelect();
      renderStudentReport();
      renderTeacherGradesTable();
      showToast('Data murid telah dihapus.', 'info');
    }

    function renderAdminStudentsTable() {
      const tbody = document.getElementById('adminStudentsTableBody');
      if (!tbody) return;
      if (!state.students.length) {
        tbody.innerHTML = '<tr><td colspan="6" class="px-4 py-6 text-center text-slate-500">Belum ada data murid.</td></tr>';
        return;
      }

      tbody.innerHTML = state.students
        .map(
          (s) => `
            <tr class="hover:bg-slate-50/80">
              <td class="px-4 py-3 font-mono text-slate-700">${escapeHtml(s.nisn)}</td>
              <td class="px-4 py-3 font-semibold text-slate-900">${escapeHtml(s.name)}</td>
              <td class="px-4 py-3 text-center text-slate-700">${escapeHtml(s.className)}</td>
              <td class="px-4 py-3 text-left text-slate-600">${escapeHtml(s.homeroomTeacher || '-')}</td>
              <td class="px-4 py-3 text-center text-slate-600">${escapeHtml(s.gender || 'L')}</td>
              <td class="px-4 py-3 text-right whitespace-nowrap">
                <button type="button" onclick="editStudentRecord('${escapeHtml(s.id)}')" class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold mr-1">Edit</button>
                <button type="button" onclick="deleteStudentRecord('${escapeHtml(s.id)}')" class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold">Hapus</button>
              </td>
            </tr>
          `
        )
        .join('');
    }

    function resetTeacherForm() {
      const editId = document.getElementById('editingTeacherId');
      if (editId) editId.value = '';
      document.getElementById('teacherForm')?.reset();
    }

    function handleTeacherFormSubmit(event) {
      event.preventDefault();
      const editingId = (document.getElementById('editingTeacherId')?.value || '').trim();
      const name = (document.getElementById('teacherNameInput')?.value || '').trim();
      const username = (document.getElementById('teacherUsernameFormInput')?.value || '').trim();
      const password = (document.getElementById('teacherPasswordFormInput')?.value || '').trim() || 'guru123';
      const className = (document.getElementById('teacherClassFormInput')?.value || '').trim() || '5A';
      const elemRaw = (document.getElementById('teacherElementsFormInput')?.value || '').trim();
      const elements = elemRaw
        ? elemRaw.split(',').map((s) => s.trim()).filter(Boolean)
        : ['Bilangan & Operasi Hitung'];

      if (!name || !username) {
        showToast('Nama dan username guru wajib diisi.', 'warning');
        return;
      }

      if (editingId) {
        const idx = state.teachers.findIndex((t) => t.id === editingId);
        if (idx !== -1) {
          state.teachers[idx] = { ...state.teachers[idx], name, username, password, className, elements };
          showToast('Data guru diperbarui.', 'success');
        }
      } else {
        state.teachers.push({
          id: `tch-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
          name,
          username,
          password,
          className,
          elements
        });
        showToast('Guru baru ditambahkan.', 'success');
      }

      saveState({ touchUpdatedAt: true, syncDrive: true });
      resetTeacherForm();
      updateAdminStats();
      renderAdminTeachersTable();
      populateTeacherFilters();
      renderActiveElementBar();
    }

    function editTeacherRecord(teacherId) {
      const tch = state.teachers.find((t) => t.id === teacherId);
      if (!tch) return;
      document.getElementById('editingTeacherId').value = tch.id;
      document.getElementById('teacherNameInput').value = tch.name;
      document.getElementById('teacherUsernameFormInput').value = tch.username;
      document.getElementById('teacherPasswordFormInput').value = tch.password;
      document.getElementById('teacherClassFormInput').value = tch.className;
      document.getElementById('teacherElementsFormInput').value = (tch.elements || []).join(', ');
      document.getElementById('teacherForm')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    async function deleteTeacherRecord(teacherId) {
      const ok = await openConfirmModal({
        title: 'Hapus Akun Guru',
        message: 'Apakah Anda yakin ingin menghapus data guru ini?',
        okLabel: 'Hapus Guru'
      });
      if (!ok) return;

      state.teachers = state.teachers.filter((t) => t.id !== teacherId);
      if (state.loggedInTeacherId === teacherId) {
        state.loggedInTeacherId = null;
      }

      saveState({ touchUpdatedAt: true, syncDrive: true });
      updateAdminStats();
      renderAdminTeachersTable();
      populateTeacherFilters();
      showToast('Data guru dihapus.', 'info');
    }

    function renderAdminTeachersTable() {
      const tbody = document.getElementById('adminTeachersTableBody');
      if (!tbody) return;
      if (!state.teachers.length) {
        tbody.innerHTML = '<tr><td colspan="5" class="px-4 py-6 text-center text-slate-500">Belum ada data guru.</td></tr>';
        return;
      }

      tbody.innerHTML = state.teachers
        .map(
          (t) => `
            <tr class="hover:bg-slate-50/80">
              <td class="px-4 py-3 font-semibold text-slate-900">${escapeHtml(t.name)}</td>
              <td class="px-4 py-3 font-mono text-slate-700">${escapeHtml(t.username)}</td>
              <td class="px-4 py-3 text-center text-slate-700">${escapeHtml(t.className)}</td>
              <td class="px-4 py-3 text-slate-600 text-xs">${escapeHtml((t.elements || []).join(', '))}</td>
              <td class="px-4 py-3 text-right whitespace-nowrap">
                <button type="button" onclick="editTeacherRecord('${escapeHtml(t.id)}')" class="px-2.5 py-1 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold mr-1">Edit</button>
                <button type="button" onclick="deleteTeacherRecord('${escapeHtml(t.id)}')" class="px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold">Hapus</button>
              </td>
            </tr>
          `
        )
        .join('');
    }

    function handleAdminCredentialsSave(event) {
      event.preventDefault();
      const newUser = (document.getElementById('adminSettingUsername')?.value || '').trim();
      const newPass = (document.getElementById('adminSettingPassword')?.value || '').trim();
      if (!newUser || !newPass) {
        showToast('Username dan kata sandi admin wajib diisi.', 'warning');
        return;
      }
      state.adminAccount = { username: newUser, password: newPass };
      saveState({ touchUpdatedAt: true, syncDrive: true });
      showToast('Kredensial administrator berhasil diperbarui.', 'success');
    }

    // ---------------- Penampil Kode index.html & Code.gs ----------------
    function getAppsScriptCodeGsSource() {
      const dbName = (state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME).replace(/'/g, "\\'");
      const fileName = (state.gdrive?.fileName || 'database-edudrive-sekolah.json').replace(/'/g, "\\'");
      return [
        `const DEFAULT_DB_NAME = '${dbName}';`,
        `const DEFAULT_FILE_NAME = '${fileName}';`,
        '',
        'function doGet(e) {',
        '  return jsonResponse({',
        '    ok: true,',
        '    message: "EduNilai Google Apps Script Web App aktif.",',
        '    timestamp: new Date().toISOString()',
        '  });',
        '}',
        '',
        'function doPost(e) {',
        '  try {',
        '    const raw = e && e.postData && e.postData.contents ? e.postData.contents : "{}";',
        '    const body = JSON.parse(raw);',
        '    const action = String(body.action || "ping").trim();',
        '    const databaseName = String(body.databaseName || DEFAULT_DB_NAME).trim() || DEFAULT_DB_NAME;',
        '    const fileName = String(body.fileName || DEFAULT_FILE_NAME).trim() || DEFAULT_FILE_NAME;',
        '',
        '    if (action === "ping") {',
        '      const file = getOrCreateDatabaseFile(fileName, databaseName, false, null);',
        '      return jsonResponse({',
        '        ok: true,',
        '        message: `Terhubung ke ${databaseName} (${file.getName()}).`,',
        '        fileId: file.getId(),',
        '        fileName: file.getName()',
        '      });',
        '    }',
        '',
        '    if (action === "createDatabase") {',
        '      const file = getOrCreateDatabaseFile(fileName, databaseName, true, body.snapshot || null);',
        '      return jsonResponse({',
        '        ok: true,',
        '        message: `Database ${databaseName} berhasil dibuat di Google Drive.`,',
        '        fileId: file.getId(),',
        '        fileName: file.getName()',
        '      });',
        '    }',
        '',
        '    if (action === "loadDatabase") {',
        '      const file = getOrCreateDatabaseFile(fileName, databaseName, false, null);',
        '      const content = file.getBlob().getDataAsString("utf-8");',
        '      const snapshot = content ? JSON.parse(content) : null;',
        '      return jsonResponse({',
        '        ok: true,',
        '        fileId: file.getId(),',
        '        fileName: file.getName(),',
        '        snapshot: snapshot',
        '      });',
        '    }',
        '',
        '    if (action === "saveDatabase") {',
        '      const snapshot = body.snapshot || {};',
        '      snapshot.databaseName = databaseName;',
        '      snapshot.exportedAt = new Date().toISOString();',
        '      const file = getOrCreateDatabaseFile(fileName, databaseName, false, snapshot);',
        '      file.setContent(JSON.stringify(snapshot, null, 2));',
        '      return jsonResponse({',
        '        ok: true,',
        '        message: `Data berhasil disimpan ke ${databaseName}.`,',
        '        fileId: file.getId(),',
        '        fileName: file.getName(),',
        '        savedAt: snapshot.exportedAt',
        '      });',
        '    }',
        '',
        '    return jsonResponse({',
        '      ok: false,',
        '      message: `Aksi tidak dikenali: ${action}`',
        '    });',
        '  } catch (err) {',
        '    return jsonResponse({',
        '      ok: false,',
        '      message: err && err.message ? err.message : "Terjadi kesalahan pada Google Apps Script."',
        '    });',
        '  }',
        '}',
        '',
        'function getOrCreateDatabaseFile(fileName, databaseName, forceNew, initialSnapshot) {',
        '  const escapedName = fileName.replace(/\'/g, "\\\\\'");',
        '  if (!forceNew) {',
        '    const existingIter = DriveApp.getFilesByName(fileName);',
        '    while (existingIter.hasNext()) {',
        '      const candidate = existingIter.next();',
        '      if (!candidate.isTrashed()) {',
        '        return candidate;',
        '      }',
        '    }',
        '    const queryIter = DriveApp.searchFiles(`title = \'${escapedName}\' and trashed = false`);',
        '    if (queryIter.hasNext()) {',
        '      return queryIter.next();',
        '    }',
        '  }',
        '',
        '  const payload = initialSnapshot || {',
        '    app: "EduNilai",',
        '    databaseName: databaseName,',
        '    version: 2,',
        '    exportedAt: new Date().toISOString(),',
        '    lastUpdatedAt: new Date().toISOString(),',
        '    students: [],',
        '    teachers: [],',
        '    grades: []',
        '  };',
        '',
        '  const created = DriveApp.createFile(fileName, JSON.stringify(payload, null, 2), MimeType.PLAIN_TEXT);',
        '  created.setDescription(databaseName);',
        '  return created;',
        '}',
        '',
        'function jsonResponse(obj) {',
        '  return ContentService',
        '    .createTextOutput(JSON.stringify(obj))',
        '    .setMimeType(ContentService.MimeType.JSON);',
        '}'
      ].join('\n');
    }

    function openSourceCodeModal(type = 'html') {
      const modal = document.getElementById('sourceCodeModal');
      const titleEl = document.getElementById('sourceCodeModalTitle');
      const subtitleEl = document.getElementById('sourceCodeModalSubtitle');
      const codeEl = document.getElementById('sourceCodeContent');
      if (!modal || !titleEl || !subtitleEl || !codeEl) return;

      if (type === 'gs') {
        titleEl.textContent = 'Kode Sumber — Code.gs (Google Apps Script)';
        subtitleEl.textContent = 'Salin kode ini ke editor Apps Script (script.google.com) lalu deploy sebagai Web App.';
        codeEl.textContent = getAppsScriptCodeGsSource();
      } else {
        titleEl.textContent = 'Kode Sumber — index.html';
        subtitleEl.textContent = 'Salin seluruh kode HTML/JS aplikasi EduNilai saat ini.';
        codeEl.textContent = `<!DOCTYPE html>\n${document.documentElement.outerHTML}`;
      }

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeSourceCodeModal() {
      const modal = document.getElementById('sourceCodeModal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function copyDisplayedSourceCode() {
      try {
        const codeText = document.getElementById('sourceCodeContent')?.textContent || '';
        if (!codeText) {
          showToast('Tidak ada kode untuk disalin.', 'warning');
          return;
        }
        const textarea = document.createElement('textarea');
        textarea.value = codeText;
        textarea.setAttribute('readonly', '');
        textarea.style.position = 'fixed';
        textarea.style.opacity = '0';
        document.body.appendChild(textarea);
        textarea.select();
        document.execCommand('copy');
        document.body.removeChild(textarea);
        showToast('Kode sumber berhasil disalin ke clipboard.', 'success');
      } catch (err) {
        console.error('Gagal menyalin kode sumber:', err);
        showToast('Gagal menyalin kode sumber.', 'error');
      }
    }

    function exportDatabaseToExcel() {
      try {
        if (!window.XLSX) {
          showToast('Pustaka ekspor Excel belum tersedia.', 'error');
          return;
        }

        const wb = window.XLSX.utils.book_new();

        const studentRows = (state.students || []).map((s) => ({
          ID: s.id || '',
          NISN: s.nisn || '',
          Nama_Murid: s.name || '',
          Kelas: s.className || '',
          Wali_Kelas: s.homeroomTeacher || '',
          Jenis_Kelamin: s.gender || 'L'
        }));
        window.XLSX.utils.book_append_sheet(
          wb,
          window.XLSX.utils.json_to_sheet(studentRows),
          'Murid'
        );

        const teacherRows = (state.teachers || []).map((t) => ({
          ID: t.id || '',
          Nama_Guru: t.name || '',
          Username: t.username || '',
          Password: t.password || '',
          Kelas: t.className || '',
          Elemen_Pembelajaran: Array.isArray(t.elements) ? t.elements.join(', ') : String(t.elements || '')
        }));
        window.XLSX.utils.book_append_sheet(
          wb,
          window.XLSX.utils.json_to_sheet(teacherRows),
          'Guru'
        );

        const gradeRows = (state.grades || []).map((g) => {
          const student = (state.students || []).find((s) => s.id === g.studentId);
          const daily = extractDailyScores(g);
          const extras = extractAssessmentExtras(g);
          const finalScore = computeFinalScore(g);
          const pred = getPredicateInfo(finalScore);
          return {
            ID: g.id || '',
            NISN: student ? student.nisn : '',
            Nama_Murid: student ? student.name : 'Murid Terhapus',
            Kelas: student ? student.className : '',
            Elemen_Pembelajaran: g.element || '',
            Semester: g.semester || 'Ganjil',
            Harian_1: daily[0],
            Harian_2: daily[1],
            Harian_3: daily[2],
            Harian_4: daily[3],
            Harian_5: daily[4],
            ASTSGs: extras.astsgs,
            ASASGs: extras.asasgs,
            Nilai_Akhir: finalScore,
            Predikat: pred.code,
            Catatan: g.note || ''
          };
        });
        window.XLSX.utils.book_append_sheet(
          wb,
          window.XLSX.utils.json_to_sheet(gradeRows),
          'Nilai'
        );

        const slugBase = (state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME)
          .toLowerCase()
          .replace(/[^a-z0-9-_]+/g, '-')
          .replace(/^-+|-+$/g, '') || 'database-edunilai';
        const fileName = `${slugBase}-${new Date().toISOString().slice(0, 10)}.xlsx`;
        window.XLSX.writeFile(wb, fileName);
        showToast(`File database ${fileName} berhasil diekspor.`, 'success');
      } catch (err) {
        console.error('Gagal mengekspor database ke Excel:', err);
        showToast('Gagal mengekspor file database (.xlsx).', 'error');
      }
    }

    function exportFullBackupJson() {
      try {
        const payload = {
          ...buildDatabaseSnapshotPayload(),
          adminAccount: state.adminAccount
        };
        const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `backup-edunilai-${new Date().toISOString().slice(0, 10)}.json`;
        a.click();
        URL.revokeObjectURL(url);
        showToast('Backup JSON berhasil diunduh.', 'success');
      } catch (err) {
        console.error('Gagal mengunduh backup JSON:', err);
        showToast('Gagal membuat file backup JSON.', 'error');
      }
    }

    async function confirmResetSampleData() {
      const ok = await openConfirmModal({
        title: 'Reset Data Contoh',
        message: 'Semua perubahan data lokal akan dikembalikan ke data awal contoh. Lanjutkan?',
        okLabel: 'Reset Sekarang'
      });
      if (!ok) return;

      const fresh = createDefaultState();
      fresh.gdrive = {
        ...fresh.gdrive,
        fileName: state.gdrive?.fileName || 'database-edudrive-sekolah.json'
      };
      state = fresh;
      saveState({ touchUpdatedAt: true, syncDrive: false });
      populateStudentSelect();
      populateGradeStudentSelect();
      populateTeacherFilters();
      renderActiveElementBar();
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      renderAdminSection();
      showToast('Data berhasil direset ke data contoh awal.', 'success');
    }

    function getFreeDriveStorageKey(roomCode) {
      const cleanCode = String(roomCode || state.gdrive?.syncRoomCode || 'edunilai-gratis')
        .trim()
        .toLowerCase()
        .replace(/[^a-z0-9-_]/g, '-');
      return `edunilai_free_drive_db_${cleanCode || 'edunilai-gratis'}`;
    }

    function saveFreeDriveDatabase(roomCode, snapshot) {
      const key = getFreeDriveStorageKey(roomCode);
      const record = {
        mode: 'free-drive',
        roomCode,
        fileName: state.gdrive?.fileName || 'database-edudrive-sekolah.json',
        updatedAt: new Date().toISOString(),
        snapshot
      };
      localStorage.setItem(key, JSON.stringify(record));
      return record;
    }

    function loadFreeDriveDatabase(roomCode) {
      const key = getFreeDriveStorageKey(roomCode);
      const raw = localStorage.getItem(key);
      if (!raw) return null;
      try {
        return JSON.parse(raw);
      } catch (err) {
        console.error('Gagal membaca database gratis:', err);
        return null;
      }
    }

    function createFreeGoogleDriveDatabase() {
      try {
        updateGoogleDriveConfigFromInputs();
        const dbName = (state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME).trim() || DEFAULT_EDUDRIVE_DB_NAME;
        const fileName = (state.gdrive?.fileName || 'database-edudrive-sekolah.json').trim() || 'database-edudrive-sekolah.json';
        const baseSlug = dbName.toLowerCase().replace(/[^a-z0-9-_]/g, '-') || 'edudrive-sekolah';
        const roomCode = (state.gdrive?.syncRoomCode || '').trim() || `${baseSlug}-${Math.random().toString(36).slice(2, 6)}`;
        const nowIso = new Date().toISOString();

        const snapshot = buildDatabaseSnapshotPayload();
        saveFreeDriveDatabase(roomCode, snapshot);

        state.gdrive = {
          ...state.gdrive,
          syncRoomCode: roomCode,
          databaseName: dbName,
          fileName,
          fileId: `free-${roomCode}`,
          lastDriveSyncAt: nowIso
        };
        saveState({ touchUpdatedAt: true, syncDrive: false });
        renderGoogleDrivePanel();
        updateAdminStats();
        showToast(
          `"${dbName}" (${fileName}) berhasil dibuat (Kode Ruang: ${roomCode}).`,
          'success'
        );
      } catch (err) {
        console.error('Gagal membuat database gratis:', err);
        showToast('Gagal membuat database gratis.', 'error');
      }
    }

    function applyCrossDeviceLinkFromUrl() {
      try {
        const params = new URLSearchParams(window.location.search || '');
        const roomParam = (params.get('room') || params.get('syncRoom') || '').trim();
        const scriptParam = (params.get('scriptUrl') || params.get('appsScriptUrl') || '').trim();
        const dbNameParam = (params.get('dbName') || '').trim();
        const autoPull = params.get('pull') === '1';

        let changed = false;
        if (roomParam) {
          state.gdrive.syncRoomCode = roomParam;
          if (!state.gdrive.fileId || String(state.gdrive.fileId).startsWith('free-')) {
            state.gdrive.fileId = `free-${roomParam}`;
          }
          changed = true;
        }
        if (scriptParam) {
          state.gdrive.appsScriptUrl = scriptParam;
          state.gdrive.deploymentId = extractDeploymentIdFromUrl(scriptParam);
          changed = true;
        }
        if (dbNameParam) {
          state.gdrive.databaseName = dbNameParam;
          changed = true;
        }

        if (changed) {
          saveState({ touchUpdatedAt: false, syncDrive: false });
          if (autoPull && (hasAppsScriptEndpoint() || roomParam)) {
            setTimeout(() => {
              syncDatabaseWithGoogleDrive();
            }, 350);
          }
        }
      } catch (err) {
        console.warn('Gagal membaca parameter tautan perangkat:', err);
      }
    }

    function buildDeviceInviteLink() {
      updateGoogleDriveConfigFromInputs();
      const baseUrl = `${window.location.origin}${window.location.pathname}`;
      const url = new URL(baseUrl);
      const roomCode = (state.gdrive?.syncRoomCode || 'edudrive-sekolah-utama').trim();
      if (roomCode) url.searchParams.set('room', roomCode);
      if (state.gdrive?.databaseName) url.searchParams.set('dbName', state.gdrive.databaseName);
      if (state.gdrive?.appsScriptUrl) url.searchParams.set('scriptUrl', state.gdrive.appsScriptUrl);
      url.searchParams.set('pull', '1');
      return url.toString();
    }

    function copyDeviceInviteLink() {
      try {
        const link = buildDeviceInviteLink();
        const tempInput = document.createElement('input');
        tempInput.value = link;
        document.body.appendChild(tempInput);
        tempInput.select();
        document.execCommand('copy');
        document.body.removeChild(tempInput);
        showToast('Tautan koneksi perangkat lain berhasil disalin ke clipboard.', 'success');
      } catch (err) {
        console.warn('Gagal menyalin tautan perangkat:', err);
        showToast('Gagal menyalin tautan perangkat.', 'warning');
      }
    }

    async function joinDeviceRoomAndSync() {
      try {
        updateGoogleDriveConfigFromInputs();
        const roomCode = (state.gdrive?.syncRoomCode || '').trim();
        if (!roomCode && !hasAppsScriptEndpoint()) {
          showToast('Isi Kode Ruang Sinkronisasi atau URL Google Apps Script terlebih dahulu.', 'warning');
          return;
        }
        if (roomCode && (!state.gdrive.fileId || String(state.gdrive.fileId).startsWith('free-'))) {
          state.gdrive.fileId = `free-${roomCode}`;
          saveState({ touchUpdatedAt: false, syncDrive: false });
        }
        await syncDatabaseWithGoogleDrive();
      } catch (err) {
        console.warn('Gagal menghubungkan perangkat lain:', err);
        showToast('Gagal menghubungkan perangkat lain.', 'warning');
      }
    }

    function renderGoogleDrivePanel() {
      const container = document.getElementById('googleDrivePanelContainer');
      if (!container) return;
      const gd = state.gdrive || createDefaultState().gdrive;
      const dbName = gd.databaseName || DEFAULT_EDUDRIVE_DB_NAME;
      const roomCode = gd.syncRoomCode || 'edudrive-sekolah-utama';

      container.innerHTML = `
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <h3 class="text-lg font-bold text-slate-900">Database Google Drive &amp; Koneksi Antar Perangkat</h3>
              <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200">
                ${escapeHtml(dbName)}
              </span>
              ${gd.appsScriptUrl ? '<span class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">Apps Script Aktif</span>' : ''}
            </div>
            <p class="text-xs text-slate-500 mt-0.5">
              Terhubung ke <strong>${escapeHtml(dbName)}</strong> di Google Drive via Google Apps Script atau Google Drive API serta sinkronisasi antar perangkat.
            </p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button
              type="button"
              onclick="testAppsScriptConnection()"
              class="px-3.5 py-2 rounded-xl border border-indigo-200 bg-indigo-50/70 hover:bg-indigo-100 text-xs font-semibold text-indigo-700 transition"
            >
              Tes Script
            </button>
            <button
              type="button"
              onclick="createFreeGoogleDriveDatabase()"
              class="px-3.5 py-2 rounded-xl border border-emerald-300 bg-emerald-50 hover:bg-emerald-100 text-xs font-semibold text-emerald-800 transition"
            >
              Buat Database Gratis
            </button>
            <button
              type="button"
              onclick="createNewGoogleDriveDatabase()"
              class="px-3.5 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-700 transition"
            >
              Buat Baru di Drive
            </button>
            <button
              type="button"
              onclick="syncDatabaseWithGoogleDrive()"
              class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-xs font-semibold text-white transition"
            >
              Sinkronkan Database
            </button>
            <button
              type="button"
              onclick="joinDeviceRoomAndSync()"
              class="px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-xs font-semibold text-white transition"
            >
              Hubungkan Perangkat
            </button>
            <button
              type="button"
              onclick="copyDeviceInviteLink()"
              class="px-3.5 py-2 rounded-xl border border-sky-300 bg-sky-50 hover:bg-sky-100 text-xs font-semibold text-sky-800 transition"
            >
              Salin Tautan Perangkat
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-6 gap-3 pt-1">
          <div>
            <label for="gdriveSyncRoomCodeInput" class="block text-xs font-semibold text-sky-700 mb-1">Kode Ruang Antar Perangkat</label>
            <input
              id="gdriveSyncRoomCodeInput"
              type="text"
              value="${escapeHtml(roomCode)}"
              onchange="updateGoogleDriveConfigFromInputs()"
              placeholder="edudrive-sekolah-utama"
              class="w-full rounded-xl border border-sky-300 bg-sky-50/30 px-3 py-2 text-xs sm:text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-sky-500"
            />
          </div>
          <div>
            <label for="gdriveDeploymentIdInput" class="block text-xs font-semibold text-indigo-700 mb-1">Deployment ID (Apps Script)</label>
            <input
              id="gdriveDeploymentIdInput"
              type="text"
              value="${escapeHtml(gd.deploymentId || extractDeploymentIdFromUrl(gd.appsScriptUrl || ''))}"
              onchange="handleDeploymentIdInputChange()"
              onkeydown="if(event.key==='Enter'){event.preventDefault();handleDeploymentIdInputChange();}"
              placeholder="AKfycbx..."
              class="w-full rounded-xl border border-indigo-300 bg-indigo-50/30 px-3 py-2 text-xs sm:text-sm font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>
          <div class="lg:col-span-2">
            <label for="gdriveAppsScriptUrlInput" class="block text-xs font-semibold text-indigo-700 mb-1">URL Google Apps Script (Web App)</label>
            <div class="flex gap-2">
              <input
                id="gdriveAppsScriptUrlInput"
                type="url"
                value="${escapeHtml(gd.appsScriptUrl || '')}"
                onchange="handleAppsScriptUrlInputChange()"
                onkeydown="if(event.key==='Enter'){event.preventDefault();saveAppsScriptUrl();}"
                placeholder="https://script.google.com/macros/s/.../exec"
                class="flex-1 min-w-0 rounded-xl border border-indigo-300 bg-indigo-50/30 px-3 py-2 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
              />
              <button
                type="button"
                onclick="saveAppsScriptUrl()"
                class="px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold transition shrink-0"
              >
                Simpan URL
              </button>
            </div>
          </div>
          <div>
            <label for="gdriveDatabaseNameInput" class="block text-xs font-semibold text-slate-600 mb-1">Nama Database Sekolah</label>
            <input
              id="gdriveDatabaseNameInput"
              type="text"
              value="${escapeHtml(dbName)}"
              onchange="updateGoogleDriveConfigFromInputs()"
              class="w-full rounded-xl border border-slate-300 px-3 py-2 text-xs sm:text-sm font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>
          <div>
            <label for="gdriveFileNameInput" class="block text-xs font-semibold text-slate-600 mb-1">Nama File di Google Drive</label>
            <input
              id="gdriveFileNameInput"
              type="text"
              value="${escapeHtml(gd.fileName || 'database-edudrive-sekolah.json')}"
              onchange="updateGoogleDriveConfigFromInputs()"
              class="w-full rounded-xl border border-slate-300 px-3 py-2 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
          </div>
        </div>

        <div class="text-xs text-slate-500">
          Deployment ID: <span class="font-mono font-semibold text-indigo-700">${escapeHtml(gd.deploymentId || extractDeploymentIdFromUrl(gd.appsScriptUrl || '') || '-')}</span> &bull;
          Ruang Perangkat: <strong class="text-sky-700">${escapeHtml(roomCode)}</strong>
        </div>

        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs text-slate-500 pt-1">
          <label class="inline-flex items-center gap-2 cursor-pointer select-none">
            <input
              id="gdriveAutoSyncCheckbox"
              type="checkbox"
              ${gd.autoSync ? 'checked' : ''}
              onchange="updateGoogleDriveConfigFromInputs()"
              class="rounded border-slate-300 text-indigo-600 focus:ring-indigo-500"
            />
            <span>Sinkronisasi otomatis ke ${escapeHtml(dbName)} saat ada perubahan nilai, murid, atau guru</span>
          </label>
          <span>
            Database: <strong class="text-slate-700">${escapeHtml(dbName)}</strong> &bull;
            File ID: <span class="font-mono text-slate-700">${escapeHtml(gd.fileId || 'Belum dibuat')}</span> &bull;
            Sinkron terakhir: <span class="font-semibold text-slate-700">${formatDateTimeId(gd.lastDriveSyncAt)}</span>
          </span>
        </div>
      `;
    }

    function handleDeploymentIdInputChange() {
      const depEl = document.getElementById('gdriveDeploymentIdInput');
      const urlEl = document.getElementById('gdriveAppsScriptUrlInput');
      const depId = (depEl?.value || '').trim();
      if (depId && urlEl) {
        urlEl.value = buildAppsScriptUrlFromDeploymentId(depId);
      }
      updateGoogleDriveConfigFromInputs();
    }

    function handleAppsScriptUrlInputChange() {
      const depEl = document.getElementById('gdriveDeploymentIdInput');
      const urlEl = document.getElementById('gdriveAppsScriptUrlInput');
      const urlVal = (urlEl?.value || '').trim();
      const extracted = extractDeploymentIdFromUrl(urlVal);
      if (extracted && depEl) {
        depEl.value = extracted;
      }
      updateGoogleDriveConfigFromInputs();
    }

    function saveAppsScriptUrl() {
      const depEl = document.getElementById('gdriveDeploymentIdInput');
      const inputEl = document.getElementById('gdriveAppsScriptUrlInput');
      let urlVal = (inputEl?.value || '').trim();
      let depVal = (depEl?.value || '').trim();

      if (depVal && !urlVal) {
        urlVal = buildAppsScriptUrlFromDeploymentId(depVal);
        if (inputEl) inputEl.value = urlVal;
      } else if (urlVal && !depVal) {
        depVal = extractDeploymentIdFromUrl(urlVal);
        if (depEl) depEl.value = depVal;
      }

      state.gdrive = {
        ...state.gdrive,
        deploymentId: depVal,
        appsScriptUrl: urlVal
      };
      saveState({ touchUpdatedAt: false, syncDrive: false });
      renderGoogleDrivePanel();
      if (urlVal) {
        showToast('Deployment ID & URL Google Apps Script berhasil disimpan.', 'success');
      } else {
        showToast('URL Google Apps Script dikosongkan dan disimpan.', 'info');
      }
    }

    function updateGoogleDriveConfigFromInputs() {
      const roomEl = document.getElementById('gdriveSyncRoomCodeInput');
      const depEl = document.getElementById('gdriveDeploymentIdInput');
      const scriptUrlEl = document.getElementById('gdriveAppsScriptUrlInput');
      const dbNameEl = document.getElementById('gdriveDatabaseNameInput');
      const fileNameEl = document.getElementById('gdriveFileNameInput');

      let resolvedUrl = scriptUrlEl
        ? scriptUrlEl.value.trim()
        : (state.gdrive?.appsScriptUrl || '').trim();
      let resolvedDepId = depEl
        ? depEl.value.trim()
        : (state.gdrive?.deploymentId || '').trim();

      if (resolvedDepId && !resolvedUrl) {
        resolvedUrl = buildAppsScriptUrlFromDeploymentId(resolvedDepId);
        if (scriptUrlEl) scriptUrlEl.value = resolvedUrl;
      } else if (resolvedUrl && !resolvedDepId) {
        resolvedDepId = extractDeploymentIdFromUrl(resolvedUrl);
        if (depEl) depEl.value = resolvedDepId;
      }

      state.gdrive = {
        ...state.gdrive,
        syncRoomCode: roomEl
          ? (roomEl.value.trim() || 'edudrive-sekolah-utama')
          : (state.gdrive?.syncRoomCode || 'edudrive-sekolah-utama'),
        deploymentId: resolvedDepId,
        appsScriptUrl: resolvedUrl,
        databaseName: (dbNameEl ? dbNameEl.value : state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME).trim() || DEFAULT_EDUDRIVE_DB_NAME,
        fileName: (fileNameEl ? fileNameEl.value : state.gdrive?.fileName || 'database-edudrive-sekolah.json').trim() || 'database-edudrive-sekolah.json',
        autoSync: Boolean(document.getElementById('gdriveAutoSyncCheckbox')?.checked)
      };
      saveState({ touchUpdatedAt: false, syncDrive: false });
      updateSyncBadge();
    }

    function hasAppsScriptEndpoint() {
      const url = String(state.gdrive?.appsScriptUrl || '').trim();
      return /^https?:\/\/script\.google\.com\/macros\/s\/[^/]+\/exec/i.test(url) || /^https?:\/\//i.test(url);
    }

    async function callAppsScriptAction(action, extraPayload = {}) {
      updateGoogleDriveConfigFromInputs();
      const scriptUrl = String(state.gdrive?.appsScriptUrl || '').trim();
      if (!scriptUrl) {
        throw new Error('URL Google Apps Script belum diisi.');
      }

      const payload = {
        action,
        databaseName: state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME,
        fileName: state.gdrive?.fileName || 'database-edudrive-sekolah.json',
        fileId: state.gdrive?.fileId || '',
        ...extraPayload
      };

      const res = await fetch(scriptUrl, {
        method: 'POST',
        headers: {
          'Content-Type': 'text/plain;charset=utf-8'
        },
        body: JSON.stringify(payload)
      });

      if (!res.ok) {
        throw new Error(`Respons Google Apps Script gagal (HTTP ${res.status}).`);
      }

      const data = await res.json();
      if (data && data.ok === false) {
        throw new Error(data.message || 'Google Apps Script mengembalikan status gagal.');
      }
      return data;
    }

    async function testAppsScriptConnection() {
      try {
        if (!hasAppsScriptEndpoint()) {
          showToast('Masukkan URL Web App Google Apps Script terlebih dahulu.', 'warning');
          return;
        }
        const res = await callAppsScriptAction('ping');
        if (res?.fileId) {
          state.gdrive.fileId = String(res.fileId);
          saveState({ touchUpdatedAt: false, syncDrive: false });
          renderGoogleDrivePanel();
          updateAdminStats();
        }
        showToast(res?.message || 'Koneksi ke Google Apps Script berhasil.', 'success');
      } catch (err) {
        console.warn('Tes koneksi Google Apps Script gagal:', err?.message || err);
        showToast(err?.message || 'Gagal menghubungi Google Apps Script.', 'warning');
      }
    }

    function buildDatabaseSnapshotPayload() {
      return {
        app: 'EduNilai',
        databaseName: state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME,
        syncRoomCode: state.gdrive?.syncRoomCode || 'edudrive-sekolah-utama',
        version: 2,
        exportedAt: new Date().toISOString(),
        lastUpdatedAt: state.lastUpdatedAt || new Date().toISOString(),
        students: state.students,
        teachers: state.teachers,
        grades: state.grades,
        activeLearningElement: state.activeLearningElement
      };
    }

    async function ensureGoogleDriveAccessToken() {
      const clientId = (state.gdrive?.clientId || '').trim();
      if (!clientId) {
        throw new Error('Google OAuth Client ID tidak digunakan; gunakan URL Google Apps Script atau kode ruang.');
      }
      if (gdriveAccessToken) {
        return gdriveAccessToken;
      }

      if (window.gapi && !gapiInitialized) {
        await new Promise((resolve) => {
          window.gapi.load('client', async () => {
            await window.gapi.client.init({
              discoveryDocs: [GDRIVE_DISCOVERY_DOC]
            });
            gapiInitialized = true;
            resolve();
          });
        });
      }

      if (!window.google?.accounts?.oauth2) {
        throw new Error('Layanan Google Identity belum termuat.');
      }

      return new Promise((resolve, reject) => {
        tokenClient = window.google.accounts.oauth2.initTokenClient({
          client_id: clientId,
          scope: GDRIVE_SCOPE,
          callback: (tokenResponse) => {
            if (tokenResponse?.error) {
              reject(new Error(tokenResponse.error_description || tokenResponse.error));
              return;
            }
            gdriveAccessToken = tokenResponse.access_token || '';
            if (window.gapi?.client) {
              window.gapi.client.setToken({ access_token: gdriveAccessToken });
            }
            resolve(gdriveAccessToken);
          }
        });
        tokenClient.requestAccessToken({ prompt: '' });
      });
    }

    async function findOrCreateDriveFile(forceNew = false) {
      await ensureGoogleDriveAccessToken();
      const fileName = state.gdrive.fileName || 'database-edudrive-sekolah.json';
      const dbName = state.gdrive.databaseName || DEFAULT_EDUDRIVE_DB_NAME;

      if (!forceNew && state.gdrive.fileId) {
        return state.gdrive.fileId;
      }

      if (!forceNew) {
        const listRes = await window.gapi.client.drive.files.list({
          q: `name='${fileName.replace(/'/g, "\\'")}' and mimeType='application/json' and trashed=false`,
          fields: 'files(id, name, modifiedTime)',
          spaces: 'drive'
        });
        const files = listRes.result?.files || [];
        if (files.length > 0) {
          state.gdrive.fileId = files[0].id;
          saveState({ touchUpdatedAt: false, syncDrive: false });
          return state.gdrive.fileId;
        }
      }

      const createRes = await window.gapi.client.drive.files.create({
        resource: {
          name: fileName,
          mimeType: 'application/json',
          description: dbName
        },
        fields: 'id, name'
      });
      const newId = createRes.result?.id;
      if (!newId) {
        throw new Error(`Gagal membuat file "${dbName}" di Google Drive.`);
      }
      state.gdrive.fileId = newId;
      saveState({ touchUpdatedAt: false, syncDrive: false });
      return newId;
    }

    async function uploadSnapshotToDrive(fileId, snapshot) {
      const token = await ensureGoogleDriveAccessToken();
      const bodyContent = JSON.stringify(snapshot, null, 2);
      const res = await fetch(
        `https://www.googleapis.com/upload/drive/v3/files/${encodeURIComponent(fileId)}?uploadType=media`,
        {
          method: 'PATCH',
          headers: {
            Authorization: `Bearer ${token}`,
            'Content-Type': 'application/json'
          },
          body: bodyContent
        }
      );
      if (!res.ok) {
        throw new Error(`Gagal mengunggah database ke Drive (HTTP ${res.status}).`);
      }
      state.gdrive.lastDriveSyncAt = new Date().toISOString();
      saveState({ touchUpdatedAt: false, syncDrive: false });
      renderGoogleDrivePanel();
      updateAdminStats();
      return res.json();
    }

    async function fetchSnapshotFromDrive(fileId) {
      const token = await ensureGoogleDriveAccessToken();
      const res = await fetch(
        `https://www.googleapis.com/drive/v3/files/${encodeURIComponent(fileId)}?alt=media`,
        {
          headers: {
            Authorization: `Bearer ${token}`
          }
        }
      );
      if (!res.ok) {
        throw new Error(`Gagal memuat database dari Drive (HTTP ${res.status}).`);
      }
      return res.json();
    }

    function applyDriveSnapshot(snapshot) {
      if (!snapshot || typeof snapshot !== 'object') return;
      if (snapshot.databaseName) {
        state.gdrive.databaseName = String(snapshot.databaseName);
      }
      if (snapshot.syncRoomCode) {
        state.gdrive.syncRoomCode = String(snapshot.syncRoomCode);
      }
      if (Array.isArray(snapshot.students)) state.students = snapshot.students;
      if (Array.isArray(snapshot.teachers)) state.teachers = snapshot.teachers;
      if (Array.isArray(snapshot.grades)) state.grades = snapshot.grades;
      if (snapshot.activeLearningElement) {
        state.activeLearningElement = snapshot.activeLearningElement;
      }
      if (snapshot.lastUpdatedAt) {
        state.lastUpdatedAt = snapshot.lastUpdatedAt;
      }
      state.gdrive.lastDriveSyncAt = new Date().toISOString();
      saveState({ touchUpdatedAt: false, syncDrive: false });

      populateStudentSelect();
      populateGradeStudentSelect();
      populateTeacherFilters();
      renderActiveElementBar();
      updateTeacherStats();
      renderTeacherGradesTable();
      renderStudentReport();
      updateAdminStats();
      renderAdminStudentsTable();
      renderAdminTeachersTable();
      renderGoogleDrivePanel();
    }

    async function createNewGoogleDriveDatabase() {
      try {
        updateGoogleDriveConfigFromInputs();
        const dbName = state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME;
        const snapshot = buildDatabaseSnapshotPayload();

        if (hasAppsScriptEndpoint()) {
          const res = await callAppsScriptAction('createDatabase', { snapshot });
          if (res?.fileId) {
            state.gdrive.fileId = String(res.fileId);
          }
          state.gdrive.lastDriveSyncAt = new Date().toISOString();
          saveState({ touchUpdatedAt: false, syncDrive: false });
          renderGoogleDrivePanel();
          updateAdminStats();
          showToast(`"${dbName}" (${state.gdrive.fileName}) berhasil dibuat di Google Drive via Apps Script.`, 'success');
          return;
        }

        createFreeGoogleDriveDatabase();
      } catch (err) {
        console.warn('Pembuatan database Drive terkendala:', err?.message || err);
        showToast(err?.message || 'Gagal membuat database di Google Drive.', 'warning');
      }
    }

    async function syncDatabaseWithGoogleDrive() {
      try {
        updateGoogleDriveConfigFromInputs();
        const dbName = state.gdrive?.databaseName || DEFAULT_EDUDRIVE_DB_NAME;

        if (hasAppsScriptEndpoint()) {
          let remoteSnapshot = null;
          try {
            const loadRes = await callAppsScriptAction('loadDatabase');
            if (loadRes?.fileId) {
              state.gdrive.fileId = String(loadRes.fileId);
            }
            remoteSnapshot = loadRes?.snapshot || loadRes?.data || null;
          } catch (readErr) {
            remoteSnapshot = null;
          }

          const localTime = Date.parse(state.lastUpdatedAt || 0) || 0;
          const remoteTime = remoteSnapshot
            ? Date.parse(remoteSnapshot.lastUpdatedAt || remoteSnapshot.exportedAt || 0) || 0
            : 0;

          if (remoteSnapshot && remoteTime > localTime && (Array.isArray(remoteSnapshot.students) || Array.isArray(remoteSnapshot.grades))) {
            applyDriveSnapshot(remoteSnapshot);
            showToast(`Data terbaru dari "${dbName}" diselaraskan ke aplikasi via Apps Script.`, 'success');
          } else {
            const snapshot = buildDatabaseSnapshotPayload();
            const saveRes = await callAppsScriptAction('saveDatabase', { snapshot });
            if (saveRes?.fileId) {
              state.gdrive.fileId = String(saveRes.fileId);
            }
            state.gdrive.lastDriveSyncAt = new Date().toISOString();
            saveState({ touchUpdatedAt: false, syncDrive: false });
            renderGoogleDrivePanel();
            updateAdminStats();
            showToast(`Data aplikasi berhasil diselaraskan ke "${dbName}" via Apps Script.`, 'success');
          }
          return;
        }

        const roomCode = (state.gdrive?.syncRoomCode || '').trim()
          || ((state.gdrive?.fileId || '').startsWith('free-')
            ? state.gdrive.fileId.replace(/^free-/, '')
            : `${dbName.toLowerCase().replace(/[^a-z0-9-_]/g, '-') || 'edudrive-sekolah'}-gratis`);
        const freeRecord = loadFreeDriveDatabase(roomCode);
        const localTime = Date.parse(state.lastUpdatedAt || 0) || 0;
        const freeTime = freeRecord?.snapshot
          ? Date.parse(freeRecord.snapshot.lastUpdatedAt || freeRecord.snapshot.exportedAt || freeRecord.updatedAt || 0) || 0
          : 0;

        if (freeRecord?.snapshot && freeTime > localTime) {
          applyDriveSnapshot(freeRecord.snapshot);
          state.gdrive.syncRoomCode = roomCode;
          state.gdrive.fileId = `free-${roomCode}`;
          saveState({ touchUpdatedAt: false, syncDrive: false });
          renderGoogleDrivePanel();
          updateAdminStats();
          showToast(`Data terbaru pada ruang "${roomCode}" diselaraskan ke perangkat ini.`, 'success');
        } else {
          saveFreeDriveDatabase(roomCode, buildDatabaseSnapshotPayload());
          state.gdrive.syncRoomCode = roomCode;
          state.gdrive.fileId = `free-${roomCode}`;
          state.gdrive.lastDriveSyncAt = new Date().toISOString();
          saveState({ touchUpdatedAt: false, syncDrive: false });
          renderGoogleDrivePanel();
          updateAdminStats();
          showToast(`Data diselaraskan ke ruang "${roomCode}" (${dbName}).`, 'success');
        }
      } catch (err) {
        console.warn('Penyelarasan database Drive tertunda:', err?.message || err);
        showToast(err?.message || 'Gagal menyelaraskan database dengan Google Drive.', 'warning');
      }
    }

    function scheduleGoogleDriveAutoSync() {
      if (!state.gdrive?.autoSync) return;
      if (!hasAppsScriptEndpoint()) return;
      if (gdriveAutoSyncTimer) {
        clearTimeout(gdriveAutoSyncTimer);
      }
      gdriveAutoSyncTimer = setTimeout(async () => {
        try {
          const res = await callAppsScriptAction('saveDatabase', {
            snapshot: buildDatabaseSnapshotPayload()
          });
          if (res?.fileId) {
            state.gdrive.fileId = String(res.fileId);
          }
          state.gdrive.lastDriveSyncAt = new Date().toISOString();
          saveState({ touchUpdatedAt: false, syncDrive: false });
        } catch (err) {
          console.warn('Auto-sync Drive tertunda:', err.message);
        }
      }, 1500);
    }

    // ---------------- Inisialisasi Aplikasi ----------------
    function initApp() {
      try {
        loadStateFromStorage();
        applyCrossDeviceLinkFromUrl();
        updateSyncBadge();
        switchView(state.currentView || 'student');
      } catch (err) {
        console.error('Gagal menginisialisasi aplikasi:', err);
        state = createDefaultState();
        switchView('student');
      }
    }

    window.addEventListener('DOMContentLoaded', initApp);
  </script>

</body></html>
