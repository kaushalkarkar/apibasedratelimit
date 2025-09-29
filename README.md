  
    private static final int MAX_REQUESTS = 100;
    private static final int TIME_WINDOW_IN_SECONDS = 60;

    public Flux<ApiResponses> login(Locale locale, MessageService messageService, UserInputDAO request)
            throws InterruptedException, ExecutionException, JsonMappingException, JsonProcessingException {

        // find user detail by username
        Mono<UserMaster> userOptional = readUserManagmentRepository.findByUserName(request.userName());
        // set in simple entity
        UserMaster userMaster = userOptional.toFuture().get();
        // check details
        if (userMaster != null && userMaster.getIsActive()) {
            RequestData requestData = loginRequestMap.get(request.userName());
            if (requestData == null
                    || requestData.getTimestamp().plusSeconds(TIME_WINDOW_IN_SECONDS).isBefore(LocalDateTime.now())) {
                requestData = new RequestData();
                loginRequestMap.put(request.userName(), requestData);
            }

        
            if (requestData.getRequestCount() >= MAX_REQUESTS) {

                return Flux.error(new ResponseStatusException(HttpStatus.CONFLICT,
                        messageService.getMessage(MESSAGE.MAX_RETRIES_EXHAUSTED)));
            }
            requestData.incrementRequestCount();

    }
