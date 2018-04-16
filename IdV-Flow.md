The IdV Flow is responsible for all routing, view logic and data collection to support proofing identities. At the appropriate place in the flow (after collecting the profile), it calls into the [Proofer Logic](#proofer-logic) with the applicant data and handles the results. There will be a dependency between the flow and the [Proofer Logic](#proofer-logic) to coordinate the necessary steps when the proofer asks for more information.

### Example Logic
- Proofing flow
  - call into [Proofer Logic](#proofer-logic) with the applicant data
  - evaluate the result
  - update the IdV state for the user
  - redirect to the next step
  - possible call again after more data collected

### Example Code
```
def proof(applicant)
  result = Idv::Proofer.proof(applicant)

  case result.status
    when Proofer::Result::ERROR
      update_idv_state(applicant, :error)
      redirect_to uh_oh_url

    when Proofer::Result::PENDING
      update_idv_state(applicant, :pending)
      redirect_to come_back_later_url

    when Proofer::Result::FAILURE
      update_idv_state(applicant)
      redirect_to idv_step_url(result.next_attribute)

    when Proofer::Result::SUCCESS
      update_idv_state(applicant, :verified)
      redirect_to idv_step_url(:next)
  end
end

```